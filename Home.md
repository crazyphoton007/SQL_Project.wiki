```{r data}
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)
generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  
  this_week <- date_to_week_mapping %>% 
    filter(
      date == format(Sys.time(), "%Y-%m-%d") 
    )
  this_week <- this_week[1, 2]
  ####################################################################################
  # overwrite this week for testing. To DO: this line will be comment out
  #this_week <- "week99"
  ####################################################################################
  list_objects <- get_bucket_df(bucket = bucket,
           prefix = folder)
  keys <- list_objects$Key
  keys_no_extension <- tools::file_path_sans_ext(keys)
  key <- keys[str_sub(keys_no_extension, -6, -1) == this_week] #Attention: when this_week is 6 characters, ie.'week00', 'week01', 'week02', 'week03' etc. need to uncomment this line
 # key <- keys[str_sub(keys_no_extension, -7, -1) == this_week] # when this_week is 7 characters: 'week0-1', 'week0-2'
  if(length(key) == 1) {
    return(key)
  } else if (length(key) > 1) {
    stop("mutiple week data available")
  }
  return(key)
}
# file_name_current <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
#                                             date_to_week_mapping = date_to_week_mapping)
 
file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
                                            date_to_week_mapping = date_to_week_mapping)
 
file_name_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)
 
file_name_previous_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)
 
file_name_previous_4years <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/",
                                                      date_to_week_mapping = date_to_week_mapping)
 
file_name_previous_5years <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/",
                                                      date_to_week_mapping = date_to_week_mapping)
 
# current year data: 2023
df<- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name,
              stringsAsFactors = F,
              )
              )
 
#df <- df[0, ]
df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")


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



Quitting from lines 854-934 (commercial-report_rm2_2_with_comment.Rmd) 
Error in `[.data.table`(.df, , `:=`(c("yld_adv_sls", "win_rate_sls", "data_points",  : 
  REAL() can only be applied to a 'numeric', not a 'character'
Calls: <Anonymous> ... generate_summary_tables_moisture -> [ -> [.data.table
In addition: Warning message:
In do_once((if (is_R_CMD_check()) stop else warning)("The function xfun::isFALSE() will be deprecated in the future. Please ",  :
  The function xfun::isFALSE() will be deprecated in the future. Please consider using base::isFALSE(x) or identical(x, FALSE) instead.
Execution halted