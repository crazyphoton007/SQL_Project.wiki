---
title: "NA Corn Commercial Product Performance Review"
subtitle: North America Corn
date: "`r format(Sys.time(), '%B, %d %Y')`"
header-includes: 
  - \usepackage{makecell}   
  - \usepackage{trimspaces}  
  - \usepackage{environ} 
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
output: 
  pdf_document:
    latex_engine: xelatex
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
knitr::opts_chunk$set(echo = FALSE, message = FALSE, warning = FALSE, comment = '')

# Only need to load the libraries, not install them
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
