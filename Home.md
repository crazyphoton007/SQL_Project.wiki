---
title:  "NA Corn Commercial Product Performance Review"
subtitle: "North America Corn"
date: "`r format(Sys.time(), '%B, %d %Y')`"
header-includes:
- \usepackage{graphicx} 
- \usepackage{makecell}  
- \usepackage[normalem]{ulem} 
- \usepackage{trimspaces}  
- \usepackage{environ} 
- \usepackage{threeparttable, threeparttablex}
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
- \usepackage{fancyhdr}
- \pretitle{\begin{center}\Large\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \pagestyle{fancy}
- \fancyhf{}
- \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
- \fancyhead[CO,CE]{\textcolor{red}{Bayer Crop Science Confidential}}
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

# It's not a good idea to include installation commands in the chunk, unless you're setting up a new environment every time.
# Instead, ensure the necessary packages are installed once, outside of the R Markdown document.

# The libraries can remain:
library(data.table)
library(tinytex)
tinytex::install_tinytex() # If you're installing TinyTeX every time, this could be inefficient. Consider doing it once outside the Rmd.
tinytex::tlmgr_update() # Same with this, consider doing it once outside of the Rmd.
library(readxl)
library(tidyverse)
library(bit64)
library(ggplot2)
library(xtable)
library(gridExtra)
library(kableExtra)
library(ggpubr)
library(grid)
library(aws.s3)
options(scipen=999) 
