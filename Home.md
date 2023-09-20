# List of packages to check
packages <- c(
  "readxl",
  "tidyverse",
  "data.table",
  "bit64",
  "ggplot2",
  "xtable",
  "gridExtra",
  "kableExtra",
  "ggpubr",
  "grid",
  "aws.s3"
)

# Create a function to check the version
get_package_version <- function(pkg_name) {
  packageDescription(pkg_name)$Version
}

# Use lapply to get the versions
versions <- lapply(packages, get_package_version)

# Combine the results
results <- data.frame(
  Package = packages,
  Version = unlist(versions)
)

# Print the results
print(results)
