```{r}
df.d.b <- df[BRAND_GROUP_H == 'Dekalb' & (BRAND_NAME_C == 'BREVANT' | BRAND_NAME_C == 'MYCOGEN')]
df.rm.d.b <- generate_summary_tables_moisture(df.d.b, by = "Prod_RM_Group")
 
df.previous.d.b <- df.previous[BRAND_GROUP_H == 'Dekalb' & (BRAND_NAME_C == 'BREVANT' | BRAND_NAME_C == 'MYCOGEN')]
df.rm.previous.d.b<- generate_summary_tables(df.previous.d.b, "Prod_RM_Group")
 
df.five.years.d.b <- df.five.years[BRAND_GROUP_H == 'Dekalb' & (BRAND_NAME_C == 'BREVANT' | BRAND_NAME_C == 'MYCOGEN'),]
df.rm.five.years.d.b <- generate_summary_tables(df.five.years.d.b, "Prod_RM_Group")
```
 
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.d.b)+y,RM_plot(df.rm.previous.d.b)+y.previous, RM_plot(df.rm.five.years.d.b) + y.overall + theme(plot.title = element_text(size = 25, face = "bold")) ,ncol=3)
```
 
```{r}
RM_table_year(df.rm.d.b,2023,df.d.b)
RM_table_year(df.rm.previous.d.b,2022,df.previous.d.b)
RM_table_year(df.rm.five.years.d.b, "2019-2023", df.five.years.d.b)
```