RM_table_year <- function(dataframe, y, original_df) {
  dataframe <- subset(dataframe, select = -comp_grp)
  
  # ... [the rest of your code stays unchanged]
  
  return(
    kable(df, row.names = FALSE) %>% 
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
      add_header_above(header = myheader, bold = T, background = "myblue3") %>% 
      row_spec(0, bold = T) %>% 
      row_spec(last_row, color = 'blue') %>%
      column_spec(2, width = "4.5em") %>%
      column_spec(3:4, width = "6.5em") %>%
      column_spec(5:6, width = "5em") %>%
      column_spec(1, width = "6em", border_left = TRUE) %>%
      column_spec(7, width = "5em", border_right = TRUE)
  )
}
