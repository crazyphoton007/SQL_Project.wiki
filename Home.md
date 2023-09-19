processing file: commercial-report_rm2_2_with_comment.Rmd
  |          |   1% [setup]                                                               trying URL 'https://yihui.org/tinytex/TinyTeX-1.tar.gz'
Content type 'application/octet-stream' length 92215165 bytes (87.9 MB)
==================================================
downloaded 87.9 MB

tlmgr: setting option sys_bin to /home/ubuntu/.local/bin.
tlmgr: updating /home/ubuntu/.TinyTeX/tlpkg/texlive.tlpdb
tlmgr: package repository https://mirror.las.iastate.edu/tex-archive/systems/texlive/tlnet (verified)
[1/1, ??:??/??:??] install: colortbl [4k]
running mktexlsr ...
done running mktexlsr.
tlmgr: package log updated: /home/ubuntu/.TinyTeX/texmf-var/web2c/tlmgr.log
tlmgr: command log updated: /home/ubuntu/.TinyTeX/texmf-var/web2c/tlmgr-commands.log
                                                                                                                                                                 

Quitting from lines 48-80 [setup] (commercial-report_rm2_2_with_comment.Rmd)
Error:
! package or namespace load failed for 'tidyverse' in loadNamespace(j <- i[[1L]], c(lib.loc, .libPaths()), versionCheck = vI[[j]]):
 namespace 'dplyr' 1.0.2 is already loaded, but >= 1.0.10 is required
Backtrace:
 1. base::library(tidyverse)
 2. base::tryCatch(...)
 3. base (local) tryCatchList(expr, classes, parentenv, handlers)
 4. base (local) tryCatchOne(expr, names, parentenv, handlers[[1L]])
 5. value[[3L]](cond)
Execution halted