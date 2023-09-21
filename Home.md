# Install the devtools package if it isn't already
if (!requireNamespace("devtools", quietly = TRUE)) {
  install.packages("devtools")
}

# Load the devtools package
library(devtools)

# List of packages and their respective versions
packages_to_install <- list(
  kableExtra = "1.2.1",
  gridExtra = "2.3",
  xtable = "1.8-4",
  bit64 = "0.9-7",
  bit = "1.1-14",
  data.table = "1.12.8",
  readxl = "1.3.1",
  tinytex = "0.26",
  forcats = "0.4.0",
  stringr = "1.4.0",
  dplyr = "1.0.2",
  purrr = "0.3.2",
  readr = "1.3.1",
  tidyr = "1.1.2",
  tibble = "3.0.3",
  tidyverse = "1.2.1",
  aws.s3 = "0.3.12",
  ggpubr = "0.4.0",
  ggplot2 = "3.1.1",
  rmarkdown = "1.12"
)

# Iterate through the list and install each package-version combination
for (package in names(packages_to_install)) {
  version <- packages_to_install[[package]]
  install_version(package, version = version, dependencies = TRUE)
}

# Print a message when done
cat("All specified package versions have been installed.\n")
