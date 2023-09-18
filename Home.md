 
\pagebreak
 
<!-- \LARGE __Commercial Dekalb Performance vs Pioneer__ -->
\section{2019-2023 Dekalb vs Pioneer By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __2022 All Trait Comparisons - `r format(Sys.time(), '%m/%d/%y')`__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using +2/-2 day RM difference__
 
\vspace{0.5em}
 
<!-- \large __Previous Year Comparison__ -->
 
\vspace{0.5em}
 
 
 
 
 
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
 
# # 
# # # df.d.p.1 -> df.d.p
# # # df.d.p.1[,"Dummy_year"] <- 2023
# # df.rm.d.p <- generate_summary_tables_moisture(df.d.p.1,2023, by = "Prod_RM_Group" )
# 
# # current year data: 2023
# df<- data.table(s3read_using(FUN = read.csv,
#               bucket = "bay-breeding-np-nadit-635590664227",
#               object = file_name,
#               stringsAsFactors = F,
#               )
#               )
# 
# #df <- df[0, ]
# df <- df[Yld_Diff_Less100_flag == T]
# df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
# df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")
 
 
```
 
 
```{r}
# previous year data:2022
if(length(file_name_previous) == 0) {
  df.previous <- df[0, ]
} else {
  df.previous<- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous,
              stringsAsFactors = F))
  
}
df.previous <- df.previous[Yld_Diff_Less100_flag == T]
df.previous.d.p <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.previous.d.p<- generate_summary_tables(df.previous.d.p, "Prod_RM_Group")
```
 
```{r}
# previous previous year data:2021
if(length(file_name_previous_previous) == 0) {
  df.previous.previous <- df[0, ]
} else {
  df.previous.previous <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_previous,
              stringsAsFactors = F))
}
 
df.previous.previous <- df.previous.previous[Yld_Diff_Less100_flag == T]
 
# previous 4 year data:2020
if(length(file_name_previous_4years) == 0) {
  df.previous.4years <- df[0, ]
} else {
  df.previous.4years <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_4years,
              stringsAsFactors = F))
}
 
df.previous.4years <- df.previous.4years[Yld_Diff_Less100_flag == T]
 
# previous 5 year data:2019
if(length(file_name_previous_5years) == 0) {
  df.previous.5years <- df[0, ]
} else {
  df.previous.5years <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_5years,
              stringsAsFactors = F))
}
 
df.previous.5years <- df.previous.5years[Yld_Diff_Less100_flag == T]
 
 
# df.five.years <- df %>% 
#   select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C) %>% 
#   bind_rows(
#     df.previous %>% 
#       select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
#   ) %>% 
#   bind_rows(
#     df.previous.previous %>% 
#       select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
#   ) %>%
#   bind_rows(
#     df.previous.4years %>% 
#       select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
#   ) %>%
#   bind_rows(
#     df.previous.5years %>% 
#       select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
#   )


# Create a list of data tables/frames you want to bind
list_of_data <- list(
  df %>% 
    select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C),
  df.previous %>% 
    select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C),
  df.previous.previous %>% 
    select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C),
  df.previous.4years %>% 
    select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C),
  df.previous.5years %>% 
    select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
)

# Use rbindlist to bind all data together
df.five.years <- rbindlist(list_of_data)

df.five.years.d.p <- df.five.years[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer',]
  
 
df.rm.five.years.d.p <- generate_summary_tables(df.five.years.d.p, "Prod_RM_Group")
```
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.d.p)+y,RM_plot(df.rm.previous.d.p)+y.previous, RM_plot(df.rm.five.years.d.p) + y.overall + theme(plot.title = element_text(size = 25, face = "bold")) ,ncol=3)
```
```{r}
RM_table_year(df.rm.d.p,2023,df.d.p)
RM_table_year(df.rm.previous.d.p,2022,df.previous.d.p)
RM_table_year(df.rm.five.years.d.p, "2019-2023", df.five.years.d.p)
```