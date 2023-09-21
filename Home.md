generate_summary_tables_moisture <- function(.df, by) {

  # Ensure necessary columns are numeric
  numeric_cols <- c("Yield_Diff", "Win_Lose", "MST_Diff", "YIELD_H")
  for (col in numeric_cols) {
    if (!is.numeric(.df[[col]])) {
      .df[[col]] <- as.numeric(.df[[col]])
    }
  }

  # Aggregate data
  .df[,c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') :=
         list(mean(Yield_Diff, na.rm = TRUE),
              sum(Win_Lose, na.rm = TRUE)/length(Win_Lose)*100, # Added na.rm = TRUE here
              length(Yield_Diff),
              mean(MST_Diff, na.rm = TRUE),
              length(unique(BR_FIELD_NAME)),
              mean(YIELD_H, na.rm = TRUE)), # Added na.rm = TRUE here
          by = by]

  # Filter rows where the by column has missing values
  .df <- .df[!is.na(.df[[by]]), ]

  # Select and return only unique rows
  sel_cols <- c(by, c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield'))
  .df.rm <- unique(.df[, ..sel_cols])

  # Further data processing and rounding
  .df.rm[[by]] <- as.factor(.df.rm[[by]])
  .df.rm$yld_adv_sls <- round(.df.rm$yld_adv_sls, 1)
  .df.rm$win_rate_sls <- round(.df.rm$win_rate_sls, 1)
  .df.rm$moisture_adv_sls <- round(.df.rm$moisture_adv_sls, 1)
  .df.rm$check_yield <- round(.df.rm$check_yield, 1)
  .df.rm <- .df.rm[num_of_locations > 10] %>% 
    mutate(comp_grp = cut(num_of_locations, breaks=c(11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4)))

  return(.df.rm)
}
