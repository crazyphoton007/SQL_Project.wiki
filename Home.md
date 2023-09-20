---
title:  __NA Corn Commercial Product Performance Review__
subtitle: <h1>North America Corn</h1>
date: "`r format(Sys.time(), '%B, %d %Y')`"
header-includes: 
- \usepackage{makecell}   
# - \usepackage{ulem}   
- \usepackage{trimspaces}  
- \usepackage{environ} 
- \usepackage{threeparttablex}
- \usepackage{threeparttable}
- \usepackage{varwidth}
- \usepackage{tabu}
- \usepackage{pdflscape}
- \usepackage{colortbl}
- \usepackage{wrapfig}
- \usepackage{multirow}
- \usepackage{float}
- \usepackage{xcolor}
- \usepackage{titling}
- \usepackage{array}
- \pretitle{\begin{center}\Large\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \usepackage{fancyhdr}
- \pagestyle{fancy}
- \fancyhf{}
- \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
- \fancyhead[CO,CE]{\textcolor{red}{Bayer Crop Science Confidential}}


- "\\setlength{\\headheight}{30pt}"
- "\\addtolength{\\topmargin}{-18pt}"
output: pdf_document
always_allow_html: yes
mainfont: Arial
fontsize: 12pt 
toc: false
indent: true 
geometry: margin=0.7in
---
\definecolor{table1}{HTML}{D9DFE1}
\definecolor{table2}{HTML}{C5DDEC}
\definecolor{table3}{HTML}{81CFEB}
\definecolor{table4}{HTML}{3E6AE1}
\definecolor{table5}{HTML}{3100F5}
\definecolor{myblue3}{HTML}{DAE5F9}
```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = FALSE)
knitr::opts_chunk$set(message = FALSE)
knitr::opts_chunk$set(warning = FALSE)
knitr::opts_chunk$set(comment = '')
#install.packages("fontspec")
#install.packages("data.table")
#install.packages("bit64")
#install.packages("ggplot2")
#install.packages("xtable")
#install.packages("kableExtra")
#install.packages("readxl")
#install.packages("gridExtra")
#install.packages("dplyr")
#devtools::install_url("https://github.com/wilkelab/cowplot/archive/0.6.3.zip")
#install.packages("ggpubr")
#install.packages("aws.s3")
library(tinytex)
tinytex::install_tinytex(force = TRUE)
tinytex::tlmgr_update()
library(readxl)
library(tidyverse)
library(data.table) 
library(bit64)
library(ggplot2)
library(xtable)
library(gridExtra)
library(kableExtra)
library(ggpubr)
library(grid)
library(aws.s3)
options(scipen=999) 
```
\tableofcontents
 
\pagebreak
 
\center
 
\section{Commercial Brand Performance vs Pioneer}
 
\vspace{0.5em}
 
\large __North America Corn - `r format(Sys.time(), '%B, %d %Y')`__
 
\small 
 
\begin{flushleft} Below is the most recent Bayer Brand Advantage data for North America Corn based on commercial trials. \end{flushleft}
\begin{flushleft}The report provides a volume weighted measure of how Bayer branded commercial products perform relative to Pioneer
commercial products in all types of commercial trials looking at like vs like, as well as all vs all trait packages (Above Ground, Above
and Below Ground).\end{flushleft}
\begin{flushleft} Analysis Methods:\end{flushleft}
 
  * Data comparisions generated for each test/location
  * All brand vs Pioneer comparisions at each location included, but limited to within +1/-3 days maturity based on the brand product RM
  * Yield advantages are weighted based on the occurance frequency of each comparison (comparisons with more locations add more to the overall advantage)
  * Data was utilized from all locations within the designated region or grouping
  * All commercial trial types with harvest data are included
  * Bars on graphs and rows in tables are only included if more than 10 locations of data is available
  * Yield difference greater or smaller than 100 bu/acre is removed 
 
\vspace{2em}
 
```{r fig.height=5,fig.width=5,fig.align="center"}
bar_color_legend=function(){
  legend.loc=data.frame('Location_Range'=c('11-25','26-50','51-100','101 and up'), `Color`=c("","","",""))
  
  colnames.style = colnames_style( linewidth = 4,size = 14, fill = NA, linecolor = "grey80" )
  tbody.style = tbody_style(size = 18, fill = NA, linewidth = 3, linecolor = 'grey80')
  fillcolor=c("#C5DDEC","#81CFEB","#3E6AE1","#3100F5")
  
  p.legend=ggtexttable(
    legend.loc, 
    rows = NULL, 
    theme=ttheme(
      colnames.style = colnames.style,
      tbody.style = tbody.style,
      padding = unit(c(1,1.4), "line")
    ))
  for( i in 2:5){
    p.legend = table_cell_bg(p.legend, column =2, row = i, fill = fillcolor[i-1], color="grey80")
  }
  top=tableGrob("Bar Color Legend", 
                theme = ttheme_minimal(
                  base_size = 16,
                  padding = unit(c(1,1,1,1), "lines"),
                  plot.margin= unit(c(1, 1, -1, 1), "lines"),
                  core = list(fg_params=list(font=2))
                ))
grid.arrange(top=top,p.legend,nrow=2)
}
bar_color_legend()
```
 
```{r create summary tables from raw data}
# create summary tables which can be consumed by plot and table function
generate_summary_tables <- function(.df, by) {
  
  
  .df[,c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = by]
  .df <- .df[!is.na(.df[[by]]), ]
  sel_cols <- c(by, c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield'))
  .df.rm <- unique(.df[, ..sel_cols])
  .df.rm[[by]] <- as.factor(.df.rm[[by]])
  .df.rm$yld_adv_sls <- round(.df.rm$yld_adv_sls,1) 
  .df.rm$win_rate_sls <- round(.df.rm$win_rate_sls,1)
  .df.rm$check_yield <- round(.df.rm$check_yield,1)
  .df.rm <- .df.rm[num_of_locations > 10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
} 
 
 
 
generate_summary_tables_moisture <- function(.df, by) {
  
 
 
  .df[,c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') :=
         list(mean(Yield_Diff, na.rm = TRUE),
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),mean(MST_Diff, na.rm = TRUE),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = by]
 
  .df <- .df[!is.na(.df[[by]]), ]
  sel_cols <- c(by, c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield'))
  .df.rm <- unique(.df[, ..sel_cols])
  .df.rm[[by]] <- as.factor(.df.rm[[by]])
  .df.rm$yld_adv_sls <- round(.df.rm$yld_adv_sls,1)
  .df.rm$win_rate_sls <- round(.df.rm$win_rate_sls,1)
  .df.rm$moisture_adv_sls <- round(.df.rm$moisture_adv_sls,1)
  .df.rm$check_yield <- round(.df.rm$check_yield,1)
  .df.rm <- .df.rm[num_of_locations > 10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}
 
 
 
 
generate_year_summary_tables <- function(dataframe) {
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  dataframe_yr01[,c('yld_delta','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
         by =c('Prod_RM_Group','PROJECTED_AGE_H')]
  dataframe_yr01 <- unique(dataframe_yr01[, list(Prod_RM_Group,PROJECTED_AGE_H,yld_delta,win_rate_sls, data_points,comparisons_won, num_of_locations, check_yield)])
  dataframe_yr01$Prod_RM_Group <- as.factor(dataframe_yr01$Prod_RM_Group)
  dataframe_yr01$yld_delta <- round(dataframe_yr01$yld_delta,1) 
  dataframe_yr01$win_rate_sls <- round(dataframe_yr01$win_rate_sls,1)
  dataframe_yr01$check_yield <- round(dataframe_yr01$check_yield,1)
  dataframe_yr01 <- dataframe_yr01[num_of_locations >10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}
 
generate_year_summary_tables_moisture <- function(dataframe) {
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  dataframe_yr01[,c('yld_delta','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),mean(MST_Diff, na.rm = TRUE),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
         by =c('Prod_RM_Group','PROJECTED_AGE_H')]
  dataframe_yr01 <- unique(dataframe_yr01[, list(Prod_RM_Group,PROJECTED_AGE_H,yld_delta,win_rate_sls, data_points,moisture_adv_sls, num_of_locations, check_yield)])
  dataframe_yr01$Prod_RM_Group <- as.factor(dataframe_yr01$Prod_RM_Group)
  dataframe_yr01$yld_delta <- round(dataframe_yr01$yld_delta,1) 
  dataframe_yr01$win_rate_sls <- round(dataframe_yr01$win_rate_sls,1)
  dataframe_yr01$moisture_adv_sls <- round(dataframe_yr01$moisture_adv_sls,1)
  dataframe_yr01$check_yield <- round(dataframe_yr01$check_yield,1)
  
  dataframe_yr01 <- dataframe_yr01[num_of_locations >10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}
 
 
```
 
```{r}
#parameter controlling report axis range and label shift
y_axis_min <- -5
y_axis_max <- 20
#y_label_shift <- 0.6
y_label_shift <- 1
```
 
 
```{r plots by sales region and product RM and Age and year 01 and product}
breeding_rm_ps_plot <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  gnad_ab_plot <- ggplot(dataframe, aes(y=adv, x=Prod_RM_Group, fill=Product_Stage_H))+ 
      geom_bar(stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") + coord_cartesian(ylim = c(ymin, ymax))+ 
      geom_text(aes(x = Prod_RM_Group, y =  if_else(adv>0,adv+y_label_shift,adv-y_label_shift),label=round(adv,1)),  
      #if_else(adv>0,adv+((max(adv)-min(adv))/50),((max(adv)-min(adv))/50)),label = round(adv, 1)),
     # position = position_dodge(width = 0.5), size =2, color = "black",hjust=0.3)+
    position = position_dodge(width = 0.5), size =4, color = "black",hjust=0.3)+
      scale_fill_manual(name="", 
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "#009900","ND"= "#99FF66"))+
      ylab("YLD Delta")+
      geom_hline(yintercept=0,size=0.2)+
      theme_bw()+
    #  scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text= element_text(size = 4, face="bold",color= "blue3",hjust =0),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
          #  legend.background = element_rect(linetype = "solid",color="black"),
            legend.key.size = unit(1, 'lines'),
            legend.position = ("bottom"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 10,face = "bold"),
            plot.title = element_text(size=18, face="bold", color= "black" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =0.5),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10,face = "bold"),
            panel.grid.major.x = element_blank(),
            axis.text = element_text(size=23, face = "bold"),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
}
# three years plot title
y.overall = ggtitle("2019-2023 Average Yield Advantage \n by Product RM Group")
y.previous = ggtitle("2022 Yield Advantage \n by Product RM Group")
y = ggtitle("2023 Yield Advantage \n by Product RM Group")
 
df_SR_name <- data.frame("REGION_NAME" = c("South & East Coast","Central Plains","Eastern Corn Belt","Illinois","Midwest","MN/WI","Northern Plains","West"), 
                        "SR_Name" = c("S&E_Coast","C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","West"))
# plot for sales region
SReg_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(REGION_NAME))
p1<-  ggplot(dataframe, aes(y=yld_adv_sls, x=SR_Name, fill=comp_grp,label = round(yld_adv_sls, 1)))+
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      coord_cartesian(ylim = c(ymin, ymax)) + 
      geom_text(aes(x = SR_Name, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Sales Region")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
 
# plot by product rm group in one year
RM_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=Prod_RM_Group, fill=comp_grp,label = round(yld_adv_sls, 1)))+
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +  
      coord_cartesian(ylim = c(ymin,ymax)) + 
      geom_text(aes(x = Prod_RM_Group, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/12),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/12))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product RM Group")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 4, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
 
 
# plot by product age 
Age_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
  # <- dataframe[PROJECTED_AGE_H != "NA",]
  #dataframe<-dataframe[dataframe$PROJECTED_AGE_H %in% c("1","2","3","4","5","6","7+")]
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=PROJECTED_AGE_H, fill=comp_grp,label = round(yld_adv_sls, 1)))+ 
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") + coord_cartesian(ylim = c(ymin, ymax)) +
      geom_text(aes(x = PROJECTED_AGE_H, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)), 
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product Age")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
 
# plot by product rm and product age
yr01_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
  if(nrow(dataframe) >= 1) {
    dataframe <- dataframe %>% 
    select(yld_delta, Prod_RM_Group, PROJECTED_AGE_H) %>% 
    pivot_wider(names_from = PROJECTED_AGE_H, values_from = yld_delta)
    if (!"0" %in% colnames(dataframe)) {
      dataframe$`0` <- NA
    } else if (!"1" %in% colnames(dataframe)) {
      dataframe$`1` <- NA
    }
    dataframe <- dataframe %>% 
    pivot_longer(names_to = "PROJECTED_AGE_H", cols = c("0", "1"), values_to = "yld_delta")
    
  }
  
  p <- ggplot(dataframe,aes(y=yld_delta, x=Prod_RM_Group, fill=PROJECTED_AGE_H,label = round(yld_delta, 1)))+
        geom_bar( stat="identity", position = position_dodge(preserve = "single"),width = 0.9, color = "gray") +  coord_cartesian(ylim = c(ymin, ymax)) +  
        geom_text(aes(x = Prod_RM_Group, y = if_else(yld_delta>0,yld_delta+shift, yld_delta-shift)), 
          #if_else(yld_delta>0,yld_delta+((max(yld_delta)-min(yld_delta))/20),
                                                  #((max(yld_delta)-min(yld_delta))/20))), 
        position = position_dodge(width = 1), size = 7, color = "black")+
        scale_fill_manual(name = "",
                      labels=c("0"="Year0","1"="Year1"),
                      values=c("0" = "#149A40","1"= "#33FA76"))+
        ylab("Yield Advantage (bu/acre)")+
        ggtitle("Yield Advantage for Yr 0 & 1 Products")+
        geom_hline(yintercept=0) +
        theme_bw()+
        theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
              legend.title = element_text(size = 20),
              legend.text = element_text(size = 20),
            #  legend.background = element_rect(linetype = "solid",color="black"),
              legend.key.size = unit(1, 'lines'),
              legend.position = ("bottom"),
              axis.title.x=element_blank(), 
              axis.text.x=element_text(angle = 0 , size = 20,face = "bold"),
              plot.title = element_text(size=30, face="bold", color= "#149A40" , hjust = 0.5),
              plot.margin=unit(c(1,1,1,1), "cm"),
              panel.margin=unit(c(.5,.5,.5,.5), "cm"),
              plot.background = element_rect(colour = "black",size =1),
              axis.text.y=element_text(size=20, face = "bold"),
              axis.title.y=element_text(size=25),
              panel.grid.major.x = element_blank(),
              panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
  return(p)
}
 
# plot by product
Prod_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=PRODUCT_NAME_Alias_H, fill=comp_grp,label = round(yld_adv_sls, 1)))+coord_cartesian(ylim = c(ymin, ymax)) + 
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      geom_text(aes(x = PRODUCT_NAME_Alias_H, y = if_else(yld_adv_sls>0,yld_adv_sls+ shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
```
 
 
 
```{r tables by sales region etc}
# table by sales region
SReg_table = function(dataframe,p, original_df){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(comp_grp,REGION_NAME))
 
if (p==2023)
  
{
  if (nrow(dataframe)==0){
cat(paste("No data available by sales region in", "2023,", "number of location <= 10")) } else{ 
  dataframe <- rbind(dataframe,original_df %>% 
    transmute(
      SR_Name = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
      # comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct() )
  dataframe <- dataframe[order(dataframe$SR_Name),]
  
  setnames(dataframe,c("Sales Region","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  last_row = nrow(dataframe)
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("2023 Sales Region Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>% column_spec(2,width = "4em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5,width = "3.5em") %>% column_spec(6,width = "5em") %>%
                        column_spec(1,width = "8em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE)
  
}}
  else{
 
 
if (nrow(dataframe)==0){
cat(paste("No data available by sales region in", "2023,", "number of location <= 10")) } else{ 
  dataframe <- rbind(dataframe,original_df %>% 
    transmute(
      SR_Name = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct() )
  dataframe <- dataframe[order(dataframe$SR_Name),]
  
  setnames(dataframe,c("2023 Sales Region","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  last_row = nrow(dataframe)
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("Sales Region Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>% column_spec(2,width = "4em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5,width = "3.5em") %>% column_spec(6,width = "5em") %>%
                        column_spec(1,width = "8em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
 
}
 
}
 
}
 
# plot by product rm
RM_table = function(dataframe,z,original_df){
dataframe <- subset(dataframe,select = -comp_grp)
 
 
 
if (z==2023){
 
if (nrow(dataframe)==0){
cat(paste("No data available by product RM in", "2023,", "number of location <= 10")) } else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      # comparisons_won = sum(Win_Lose),
      moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
    #dataframe <- dataframe[order(dataframe$Product_RM_Group),]
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("2023 Product RM Group Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}}
 
else{
  if (nrow(dataframe)==0){
cat(paste("No data available by product RM in", "2023,", "number of location <= 10")) } else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
    #dataframe <- dataframe[order(dataframe$Product_RM_Group),]
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("2023 Product RM Group Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
  
  
}
}
}
 
# table by product rm across years
RM_table_year = function(dataframe,y,original_df){
dataframe <- subset(dataframe,select = -comp_grp)
if ( y==2023) {
 
if (nrow(dataframe)==0){
cat(paste0("No data available by product RM in ", y, ", number of location <= 10")) } else if(nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == "2019-2023") {
  cat(paste("No data available by product RM in", "2019-2023,", "number of location <= 10"))
} else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
  h1 <- paste(y,"Product RM Group Data",sep=" ")
  myheader <- c(h1 = 7)
  names(myheader) <- c(h1)
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(header = myheader,bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}}
else{
  
  
  if (nrow(dataframe)==0){
cat(paste0("No data available by product RM in ", y, ", number of location <= 10")) } else if(nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == "2019-2023") {
  cat(paste("No data available by product RM in", "2019-2023,", "number of location <= 10"))
} else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
  h1 <- paste(y,"Product RM Group Data",sep=" ")
  myheader <- c(h1 = 7)
  names(myheader) <- c(h1)
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(header = myheader,bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
  
  
  
}
}
}
 
 
# table by age
Age_table = function(dataframe){
dataframe <- subset(dataframe,PROJECTED_AGE_H != "",select = -comp_grp)
 
 
if (nrow(dataframe) == 0) {
  cat(paste("No data available by product age in", "2023,", "number of location <= 10"))
} else {
  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  #dataframe$PROJECTED_AGE_H<- factor(dataframe$PROJECTED_AGE_H, levels = c("1","2","3","4","5","6","7+"))
  dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]
  setnames(dataframe,c("Age","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("2023 Product Age Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% 
                        column_spec(2:4,width = "6em") %>%
                        column_spec(3,width = "7em") %>%
                        column_spec(5:6,width = "5.5em") %>%
                        column_spec(1,width = "3em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}
 
}
 
 
# table by product rm and age
yr01_table = function(dataframe){
dataframe <- subset(dataframe,select = -comp_grp)
if(nrow(dataframe) == 0) {
  cat(paste("No data available by product RM and product age 0, 1 in", "2023,", "\n number of location <= 10"))
} else {
  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  #dataframe <- dataframe %>% dplyr :: arrange(Prod_RM_Group,Prod_RM_Group)
  dataframe <- dataframe[order(dataframe$Prod_RM_Group),]
  #dataframe$PROJECTED_AGE_H<- factor(dataframe$PROJECTED_AGE_H, levels = c("1","2","3","4","5","6","7+"))
  dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]
  setnames(dataframe,c("Prod RM Group","Age","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,2,7,5,6,8,3,4))
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                add_header_above(c("Year 0 and 1 Product Data"=8), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% column_spec(2,width = "2.1em") %>%
                        column_spec(3,width = "3.6em") %>%
                        column_spec(7,width = "4.9em") %>%  column_spec(6,width = "3.2em") %>%
                        column_spec(4:5,width = "6.5em") %>%
                        column_spec(1,width = "5.1em",border_left = TRUE) %>%
                        column_spec(8,width = "5.6em",border_right = TRUE) 
}
 
}
```
 
 
\pagebreak
 
<!-- \LARGE __Commercial Dekalb Performance vs Pioneer__ -->
\section{2019-2023 Dekalb vs Pioneer By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __2022 All Trait Comparisons - `r format(Sys.time(), '%m/%d/%y')`__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using +1/-3 day RM difference__
 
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
  #key <- keys[str_sub(keys_no_extension, -7, -1) == this_week] # when this_week is 7 characters: 'week0-1', 'week0-2'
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
df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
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
 
dfs_list <- list(df, df.previous, df.previous.previous, df.previous.4years, df.previous.5years)
df.five.years <- do.call(rbind, lapply(dfs_list, function(x) {
  x[, c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")]
}))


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
 
\pagebreak
 
<!-- \LARGE __Commercial Dekalb Performance vs Pioneer__ -->
\section{2019-2023 Dekalb vs Brevant By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __2020 All Trait Comparisons - `r format(Sys.time(), '%m/%d/%y')`__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using +1/-3 day RM difference__
 
\vspace{0.5em}
 
<!-- \large __Previous Year Comparison__ -->
 
\vspace{0.5em}
 
 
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
 
 
\pagebreak
 
<!-- \LARGE __Commercial CHANNEL Performance vs Pioneer__ -->
\section{2019-2023 Channel vs Pioneer By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __2020 All Trait Comparisons - `r format(Sys.time(), '%m/%d/%y')`__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using +1/-3 day RM difference__
 
\vspace{0.5em}
 
<!-- \large __Previous Year Comparison__ -->
 
\vspace{0.5em}
 
```{r}
df.c.p <- df[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
df.rm.c.p<- generate_summary_tables_moisture(df.c.p, "Prod_RM_Group")
```
 
 
```{r}
df.previous.c.p <- df.previous[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
df.rm.previous.c.p <- generate_summary_tables(df.previous.c.p, "Prod_RM_Group")
```
 
```{r}
df.five.years.c.p <- df.five.years[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
df.rm.five.years.c.p <- generate_summary_tables(df.five.years.c.p, "Prod_RM_Group")
```
 
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.c.p)+y,RM_plot(df.rm.previous.c.p)+y.previous, RM_plot(df.rm.five.years.c.p) + y.overall + theme(plot.title = element_text(size = 25, face = "bold")), ncol=3)
```
 
```{r}
RM_table_year(df.rm.c.p,2023,df.c.p)
RM_table_year(df.rm.previous.c.p,2022,df.previous.c.p)
RM_table_year(df.rm.five.years.c.p, "2019-2023", df.five.years.c.p)
```
\pagebreak
 
<!-- \LARGE __Commercial Regional Performance vs Comp All Alt__ -->
\section{2019-2023 Regional vs All Alt(Including Pioneer) By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __2022 All Trait Comparisons__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using +1/-3 day RM difference__
 
\vspace{0.5em}
 
<!-- \large __Previous Year Comparison__ -->
 
\vspace{0.5em}
 
```{r}
df.r.a <- df[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')]
 
df.rm.r.a <- generate_summary_tables_moisture(df.r.a, "Prod_RM_Group")
```
 
 
```{r}
df.previous.r.a <- df.previous[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')]
 
df.rm.previous.r.a <- generate_summary_tables(df.previous.r.a, "Prod_RM_Group")
```
 
 
```{r}
df.five.years.r.a <- df.five.years[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')]
df.rm.five.years.r.a <- generate_summary_tables(df.five.years.r.a, "Prod_RM_Group")
```
 
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.r.a)+y,RM_plot(df.rm.previous.r.a)+y.previous, RM_plot(df.rm.five.years.r.a)+y.overall + 
               theme(plot.title = element_text(size = 25, face = "bold")), ncol=3)
```
 
```{r}
RM_table_year(df.rm.r.a, 2023,df.r.a)
RM_table_year(df.rm.previous.r.a, 2022,df.previous.r.a)
RM_table_year(df.rm.five.years.r.a, "2019-2023", df.five.years.r.a)
```
 