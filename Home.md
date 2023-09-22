# Libraries and environment setup
# Uncomment these if installing for the first time
# install.packages("aws.s3")
# install.packages("aws.s3", repos = "https://cran.rstudio.com/", type = "source")
# install.packages("ggpubr", repos = "https://cran.rstudio.com/", type = "source")

library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
library(data.table)
Sys.setenv(TZ = "America/Chicago")

## Data Processing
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
  #this_week <- this_week[1, 2]

  ####################################################################################
  # overwrite this week for testing. To DO: this line will be comment out
  this_week <- "week99"
  ####################################################################################
  list_objects <- get_bucket_df(bucket = bucket,
           prefix = folder)
  keys <- list_objects$Key
  keys_no_extension <- tools::file_path_sans_ext(keys)
  key <- keys[str_sub(keys_no_extension, -6, -1) == this_week]
  if(length(key) == 1) {
    return(key)
  } else if (length(key) > 1) {
    stop("mutiple week data available")
  }
  return(key)
}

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
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = file_name,
                              stringsAsFactors = F)
)

## Render the Rmarkdown file
st = format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_", st, "_", this_week, ".pdf")

rmarkdown::render("commercial-report_rm2_2_with_comment.Rmd", 
                  output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = new.env())



**********

# install.packages("aws.s3")
# install.packages("aws.s3", repos = "https://cran.rstudio.com/", type = "source")
# install.packages("ggpubr", repos = "https://cran.rstudio.com/", type = "source")

library(rmarkdown)
library(ggpubr)

library(aws.s3)
library(tidyverse)
Sys.setenv(TZ = "America/Chicago")
date_to_week_mapping <- s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)
this_week <- date_to_week_mapping %>%
  filter(
    date == format(Sys.time(), "%Y-%m-%d")
  )
# this_week <- this_week[1, 2]

# overwrite this week for testing : WARNING - make sure to comment this out
this_week <- "week99"

st=format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_",st, "_", this_week, ".pdf")
rmarkdown::render("commercial-report_rm2_2_with_comment.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = new.env())


> # install.packages("aws.s3")
> # install.packages("aws.s3", repos = "https://cran.rstudio.com/", type = "source")
> # install.packages("ggpubr", repos = "https://cran.rstudio.com/", type = "source")
> 
> library(rmarkdown)
> library(ggpubr)
> 
> library(aws.s3)
> library(tidyverse)
> Sys.setenv(TZ = "America/Chicago")
> date_to_week_mapping <- s3read_using(
+   read.csv,
+   bucket = "bay-breeding-np-nadit-635590664227",
+   object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
+   stringsAsFactors = F
+ )
> this_week <- date_to_week_mapping %>%
+   filter(
+     date == format(Sys.time(), "%Y-%m-%d")
+   )
Error in date == format(Sys.time(), "%Y-%m-%d") : 
  comparison (==) is possible only for atomic and list types


