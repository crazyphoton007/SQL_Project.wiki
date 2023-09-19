<html>
<body>
<!--StartFragment-->

R version 4.2.2 Patched (2022-11-10 r83330) Platform: x86_64-pc-linux-gnu (64-bit) Running under: Ubuntu 20.04.5 LTS  Matrix products: default BLAS:   /usr/lib/x86_64-linux-gnu/blas/libblas.so.3.9.0 LAPACK: /usr/lib/x86_64-linux-gnu/lapack/liblapack.so.3.9.0  locale:  [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C               LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8     LC_MONETARY=en_US.UTF-8     [6] LC_MESSAGES=en_US.UTF-8    LC_PAPER=en_US.UTF-8       LC_NAME=C                  LC_ADDRESS=C               LC_TELEPHONE=C             [11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C         attached base packages: [1] grid      stats     graphics  grDevices utils     datasets  methods   base       other attached packages:  [1] kableExtra_1.3.4  gridExtra_2.3     xtable_1.8-4      bit64_4.0.5       bit_4.0.5         data.table_1.14.8 readxl_1.4.1       [8] tinytex_0.46      forcats_1.0.0     stringr_1.5.0     dplyr_1.1.3       purrr_1.0.2       readr_2.1.3       tidyr_1.3.0       [15] tibble_3.2.1      tidyverse_1.3.2   aws.s3_0.3.21     ggpubr_0.6.0      ggplot2_3.4.3     rmarkdown_2.18     loaded via a namespace (and not attached):  [1] httr_1.4.4          viridisLite_0.4.2   jsonlite_1.8.7      carData_3.0-5       modelr_0.1.10       assertthat_0.2.1     [7] googlesheets4_1.0.1 cellranger_1.1.0    yaml_2.3.7          pillar_1.9.0        backports_1.4.1     glue_1.6.2          [13] digest_0.6.33       ggsignif_0.6.4      rvest_1.0.3         colorspace_2.1-0    cowplot_1.1.1       htmltools_0.5.6     [19] pkgconfig_2.0.3     broom_1.0.1         haven_2.5.1         webshot_0.5.5       scales_1.2.1        svglite_2.1.1       [25] tzdb_0.4.0          timechange_0.2.0    googledrive_2.0.0   farver_2.1.1        generics_0.1.3      car_3.1-2           [31] withr_2.5.0         cli_3.6.1           magrittr_2.0.3      crayon_1.5.2        evaluate_0.21       fs_1.6.3            [37] fansi_1.0.4         rstatix_0.7.2       xml2_1.3.5          tools_4.2.2         hms_1.1.3           gargle_1.2.1        [43] lifecycle_1.0.3     munsell_0.5.0       reprex_2.0.2        compiler_4.2.2      systemfonts_1.0.4   rlang_1.1.1         [49] rstudioapi_0.15.0   aws.signature_0.6.0 labeling_0.4.3      base64enc_0.1-3     gtable_0.3.4        abind_1.4-5         [55] DBI_1.1.3           curl_5.0.2          R6_2.5.1            lubridate_1.9.2     knitr_1.44          fastmap_1.1.1       [61] utf8_1.2.3          stringi_1.7.12      vctrs_0.6.3         dbplyr_2.2.1        tidyselect_1.2.0    xfun_0.40
--

R version 3.5.3 (2019-03-11)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 18.04.2 LTS

Matrix products: default
BLAS: /usr/lib/x86_64-linux-gnu/atlas/libblas.so.3.10.3
LAPACK: /usr/lib/x86_64-linux-gnu/atlas/liblapack.so.3.10.3

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C               LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8     LC_MONETARY=en_US.UTF-8   
 [6] LC_MESSAGES=en_US.UTF-8    LC_PAPER=en_US.UTF-8       LC_NAME=C                  LC_ADDRESS=C               LC_TELEPHONE=C            
[11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

attached base packages:
[1] grid      stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
 [1] ggpubr_0.4.0      kableExtra_1.2.1  gridExtra_2.3     xtable_1.8-4      bit64_0.9-7       bit_1.1-14        data.table_1.12.8
 [8] readxl_1.3.1      tinytex_0.26      forcats_0.4.0     stringr_1.4.0     dplyr_1.0.2       purrr_0.3.2       readr_1.3.1      
[15] tidyr_1.1.2       tibble_3.0.3      ggplot2_3.1.1     tidyverse_1.2.1   aws.s3_0.3.21     rmarkdown_1.12   

loaded via a namespace (and not attached):
 [1] Rcpp_1.0.1          lubridate_1.7.4     assertthat_0.2.1    digest_0.6.18       aws.signature_0.4.4 R6_2.4.0           
 [7] cellranger_1.1.0    plyr_1.8.4          backports_1.1.4     evaluate_0.13       httr_1.4.0          pillar_1.4.6       
[13] rlang_0.4.7         lazyeval_0.2.2      curl_3.3            rstudioapi_0.10     car_3.0-2           webshot_0.5.1      
[19] foreign_0.8-71      munsell_0.5.0       broom_0.7.0         compiler_3.5.3      modelr_0.1.4        xfun_0.6           
[25] pkgconfig_2.0.2     base64enc_0.1-3     htmltools_0.3.6     tidyselect_1.1.0    rio_0.5.16          viridisLite_0.3.0  
[31] crayon_1.3.4        withr_2.1.2         jsonlite_1.6        gtable_0.3.0        lifecycle_0.2.0     magrittr_1.5       
[37] scales_1.0.0        zip_2.0.1           carData_3.0-2       cli_1.1.0           stringi_1.4.3       ggsignif_0.6.0     
[43] xml2_1.2.0          ellipsis_0.3.1      generics_0.0.2      vctrs_0.3.4         openxlsx_4.1.0      tools_3.5.3        
[49] glue_1.4.2          hms_0.4.2           abind_1.4-5         colorspace_1.4-1    rstatix_0.6.0       rvest_0.3.3        
[55] knitr_1.22          haven_2.1.0        


