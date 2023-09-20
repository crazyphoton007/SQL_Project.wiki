Quitting from lines 933-972 [unnamed-chunk-19] (commercial-report_rm2_2_with_comment.Rmd)
Error in `.checkTypos()`:
! Object 'Yld_Diff_Less100_flag' not found amongst 
Backtrace:
 1. df.previous.5years[Yld_Diff_Less100_flag == TRUE]
 2. data.table:::`[.data.table`(...)
 3. base::tryCatch(...)
 4. base (local) tryCatchList(expr, classes, parentenv, handlers)
 5. base (local) tryCatchOne(expr, names, parentenv, handlers[[1L]])
 6. value[[3L]](cond)
 7. data.table:::.checkTypos(e, names_x)
Execution halted

No LaTeX installation detected (LaTeX is required to create PDF output). You should install a LaTeX distribution for your platform: https://www.latex-project.org/get/

  If you are not sure, you may install TinyTeX in R: tinytex::install_tinytex()

  Otherwise consider MiKTeX on Windows - http://miktex.org

  MacTeX on macOS - https://tug.org/mactex/
  (NOTE: Download with Safari rather than Chrome _strongly_ recommended)

  Linux: Use system package manager