Error in paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_",  : 
  object 'this_week' not found
> rmarkdown::render("commercial-report_rm2_2_with_comment.Rmd", output_format = "pdf_document",
+                   output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
+                   envir = new.env())
Error in get(method, envir = home) : 
  lazy-load database '/usr/local/lib/R/site-library/rmarkdown/R/rmarkdown.rdb' is corrupt
In addition: Warning messages:
1: In .registerS3method(fin[i, 1], fin[i, 2], fin[i, 3], fin[i, 4],  :
  restarting interrupted promise evaluation
2: In get(method, envir = home) :
  restarting interrupted promise evaluation
3: In get(method, envir = home) : internal error -3 in R_decompress1