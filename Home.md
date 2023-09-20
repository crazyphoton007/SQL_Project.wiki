library(dplyr)
library(purrr)

df_list <- list(df, df.previous, df.previous.previous, df.previous.4years, df.previous.5years)

df.five.years <- map_dfr(df_list, ~ select(., BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C))
