#!/bin/bash

# Define an array of packages and their versions (from R 3.5.3)
declare -A packages
packages[ggpubr]=0.4.0
packages[kableExtra]=1.2.1
packages[bit64]=0.9-7
packages[data.table]=1.12.8
packages[readxl]=1.3.1
packages[tinytex]=0.26
packages[forcats]=0.4.0
packages[stringr]=1.4.0
packages[dplyr]=1.0.2
packages[purrr]=0.3.2
packages[readr]=1.3.1
packages[tidyr]=1.1.2
packages[tibble]=3.0.3
packages[ggplot2]=3.1.1
packages[tidyverse]=1.2.1
packages[aws.s3]=0.3.21
packages[rmarkdown]=1.12

# Install devtools first
R -e "install.packages('devtools', repos = 'https://cloud.r-project.org/')"

# Loop over the array and install each package with its specified version
for pkg in "${!packages[@]}"; do
    version=${packages[$pkg]}
    R -e "devtools::install_version('$pkg', version = '$version', repos = 'https://cloud.r-project.org/')"
done
