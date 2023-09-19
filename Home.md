I tried to run my Rmd script in R4.2 and it gives the pdf report in different order i.e table then heading and then chart. However the code I have given is heading then Chart and then table. While if same Rmd script I run in R3.5 it generate in correct format. Could you please tell me which package is creating this problem. Please find the headers and the package below which I have used.

`title:  ********************* subtitle: <h1>*************</h1> date: "`r format(Sys.time(), '%B, %d %Y')\`"
header-includes:

- \\usepackage{makecell}

- \\usepackage{trimspaces}

- \\usepackage{environ}

- \\usepackage{threeparttablex}

- \\usepackage{threeparttable}

- \\usepackage{varwidth}

- \\usepackage{tabu}

- \\usepackage{pdflscape}

- \\usepackage{colortbl}

- \\usepackage{wrapfig}

- \\usepackage{multirow}

- \\usepackage{float}

- \\usepackage{xcolor}

- \\usepackage{titling}

- \\usepackage{array}

- \\pretitle{\\begin{center}\\Large\\includegraphics\[width=4cm\]{logo.png}\\\[\\bigskipamount\]}

- \\posttitle{\\end{center}}

- \\usepackage{fancyhdr}

- \\pagestyle{fancy}

- \\fancyhf{}

- \\rhead{\\includegraphics\[width = .05\\textwidth\]{bayer_logo.png}}

- \\fancyhead\[CO,CE\]{\\textcolor{red}{\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*}}

- "\\setlength{\\headheight}{30pt}"

- "\\addtolength{\\topmargin}{-18pt}"

output: pdf_document
always_allow_html: yes
mainfont: Arial
fontsize: 12pt
toc: false
indent: true
geometry: margin=0.7in\`

\`---
\\definecolor{table1}{HTML}{D9DFE1}
\\definecolor{table2}{HTML}{C5DDEC}
\\definecolor{table3}{HTML}{81CFEB}
\\definecolor{table4}{HTML}{3E6AE1}
\\definecolor{table5}{HTML}{3100F5}
\\definecolor{myblue3}{HTML}{DAE5F9}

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
# tinytex::install_tinytex(force = TRUE)
# tinytex::tlmgr_update()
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
options(scipen=999) `

`I tried to downgrade the package version but it says that this package is not available for this version of R.` 
```

Your post appears to contain code that is not properly formatted as code. Please indent all code by 4 spaces using the code toolbar button or the CTRL+K keyboard shortcut. For more editing help, click the [?] toolbar icon.