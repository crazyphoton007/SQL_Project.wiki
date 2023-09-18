output file: commercial-report_rm2_2_with_comment.knit.md

/opt/conda/bin/pandoc +RTS -K512m -RTS commercial-report_rm2_2_with_comment.knit.md --to latex --from markdown+autolink_bare_uris+tex_math_single_backslash --output commercial-report_rm2_2_with_comment.tex --lua-filter /usr/local/lib/R/site-library/rmarkdown/rmarkdown/lua/pagebreak.lua --lua-filter /usr/local/lib/R/site-library/rmarkdown/rmarkdown/lua/latex-div.lua --embed-resources --standalone --highlight-style tango --pdf-engine pdflatex --variable graphics --include-in-header /tmp/RtmpVAREGs/rmarkdown-stradcc6ae019a.html --include-in-header /tmp/RtmpVAREGs/rmarkdown-stradcc25d3c06c.html 
! LaTeX Error: Option clash for package ulem.

Error: LaTeX failed to compile commercial-report_rm2_2_with_comment.tex. See https://yihui.org/tinytex/r/#debugging for debugging tips. See commercial-report_rm2_2_with_comment.log for more info.
Execution halted