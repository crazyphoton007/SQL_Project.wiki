df.five.years <- df %>% 
  select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C) %>% 
  bind_rows(
    df.previous %>% 
      select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
  ) %>% 
  bind_rows(
    df.previous.previous %>% 
      select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
  ) %>%
  bind_rows(
    df.previous.4years %>% 
      select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
  ) %>%
  bind_rows(
    df.previous.5years %>% 
      select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
  )