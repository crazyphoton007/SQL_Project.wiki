# Load necessary library
install.packages("devtools")
library(devtools)

# List of packages and their versions
packages <- c(
  "readxl" = "1.3.1",
  "tidyverse" = "1.2.1",
  "data.table" = "1.12.8",
  "bit64" = "0.9-7",
  "ggplot2" = "3.1.1",
  "xtable" = "1.8-4",
  "gridExtra" = "2.3",
  "kableExtra" = "1.2.1",
  "ggpubr" = "0.4.0",
  "aws.s3" = "0.3.12"
)

# Install each package with its version
for (pkg in names(packages)) {
  version <- packages[pkg]
  devtools::install_version(pkg, version = version)
}
