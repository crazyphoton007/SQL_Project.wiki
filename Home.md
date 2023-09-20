```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.d.p)+y,RM_plot(df.rm.previous.d.p)+y.previous, RM_plot(df.rm.five.years.d.p) + y.overall + theme(plot.title = element_text(size = 25, face = "bold")) ,ncol=3)
```
 
```{r}
RM_table_year(df.rm.d.p,2023,df.d.p)
RM_table_year(df.rm.previous.d.p,2022,df.previous.d.p)
RM_table_year(df.rm.five.years.d.p, "2019-2023", df.five.years.d.p)
```