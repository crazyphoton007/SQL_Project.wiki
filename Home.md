dfs_list <- list(df, df.previous, df.previous.previous, df.previous.4years, df.previous.5years)
df.five.years <- do.call(rbind, lapply(dfs_list, function(x) {
  x[, c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")]
}))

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
