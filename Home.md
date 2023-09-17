output file: commercial-report_rm2_2_with_comment.knit.md

/opt/conda/bin/pandoc +RTS -K512m -RTS commercial-report_rm2_2_with_comment.knit.md --to latex --from markdown+autolink_bare_uris+tex_math_single_backslash --output commercial-report_rm2_2_with_comment.tex --lua-filter /usr/local/lib/R/site-library/rmarkdown/rmarkdown/lua/pagebreak.lua --lua-filter /usr/local/lib/R/site-library/rmarkdown/rmarkdown/lua/latex-div.lua --embed-resources --standalone --highlight-style tango --pdf-engine pdflatex --variable graphics --include-in-header /tmp/Rtmp0QqhCP/rmarkdown-str3021594b60be.html --include-in-header /tmp/Rtmp0QqhCP/rmarkdown-str302123f474df.html 
! LaTeX Error: Option clash for package ulem.

Error: LaTeX failed to compile commercial-report_rm2_2_with_comment.tex. See https://yihui.org/tinytex/r/#debugging for debugging tips. See commercial-report_rm2_2_with_comment.log for more info.
In addition: Warning messages:
1: The `size` argument of `element_line()` is deprecated as of ggplot2 3.4.0.
i Please use the `linewidth` argument instead. 
2: The `size` argument of `element_rect()` is deprecated as of ggplot2 3.4.0.
i Please use the `linewidth` argument instead. 
3: The `panel.margin` argument of `theme()` is deprecated as of ggplot2 2.2.0.
i Please use the `panel.spacing` argument instead. 
4: Removed 2 rows containing missing values (`geom_bar()`). 
5: Removed 2 rows containing missing values (`geom_text()`). 
6: Removed 2 rows containing missing values (`geom_bar()`). 
7: Removed 2 rows containing missing values (`geom_text()`). 
8: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
i Please use `linewidth` instead. 
Execution halted