library(data.table)

# Utility function to read data from S3 and convert to data.table
read_s3_to_dt <- function(file_name) {
  if (length(file_name) == 0) {
    return(data.table())
  } else {
    df <- s3read_using(FUN = read.csv,
                       bucket = "bay-breeding-np-nadit-635590664227",
                       object = file_name,
                       stringsAsFactors = F)
    return(data.table(df))
  }
}

# Read previous previous year data: 2021
df.previous.previous <- read_s3_to_dt(file_name_previous_previous)
df.previous.previous <- df.previous.previous[Yld_Diff_Less100_flag == TRUE]

# Read previous 4 year data: 2020
df.previous.4years <- read_s3_to_dt(file_name_previous_4years)
df.previous.4years <- df.previous.4years[Yld_Diff_Less100_flag == TRUE]

# Read previous 5 year data: 2019
df.previous.5years <- read_s3_to_dt(file_name_previous_5years)
df.previous.5years <- df.previous.5years[Yld_Diff_Less100_flag == TRUE]

# Combining all data into df.five.years
selected_columns <- .(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)

df.five.years <- rbindlist(list(df[, ..selected_columns], 
                                df.previous[, ..selected_columns],
                                df.previous.previous[, ..selected_columns],
                                df.previous.4years[, ..selected_columns],
                                df.previous.5years[, ..selected_columns]))

df.five.years.d.p <- df.five.years[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']

# Assuming 'generate_summary_tables' function is previously defined and can be used with data.table
df.rm.five.years.d.p <- generate_summary_tables(df.five.years.d.p, "Prod_RM_Group")
