# Initializing an empty data frame with the desired columns
df.five.years <- data.frame(BR_FIELD_NAME=character(0), 
                            YIELD_H=numeric(0), 
                            Yield_Diff=numeric(0), 
                            Win_Lose=character(0), 
                            Prod_RM_Group=character(0), 
                            BRAND_GROUP_H=character(0), 
                            BRAND_NAME_C=character(0), 
                            BRAND_GROUP_C=character(0), 
                            stringsAsFactors=FALSE)

# Appending each data frame's selected rows to df.five.years
df.five.years <- rbind(df.five.years, df[c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")])
df.five.years <- rbind(df.five.years, df.previous[c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")])
df.five.years <- rbind(df.five.years, df.previous.previous[c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")])
df.five.years <- rbind(df.five.years, df.previous.4years[c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")])
df.five.years <- rbind(df.five.years, df.previous.5years[c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")])
