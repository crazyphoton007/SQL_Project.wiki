output file: commercial-report_rm2_2_with_comment.knit.md

/opt/conda/bin/pandoc +RTS -K512m -RTS commercial-report_rm2_2_with_comment.knit.md --to latex --from markdown+autolink_bare_uris+tex_math_single_backslash --output commercial-report_rm2_2_with_comment.tex --lua-filter /usr/local/lib/R/site-library/rmarkdown/rmarkdown/lua/pagebreak.lua --lua-filter /usr/local/lib/R/site-library/rmarkdown/rmarkdown/lua/latex-div.lua --self-contained --highlight-style tango --pdf-engine xelatex --variable graphics --include-in-header /tmp/RtmptZB0C8/rmarkdown-str32a17e9ab25e.html --include-in-header /tmp/RtmptZB0C8/rmarkdown-str32a15523d3c8.html 
tlmgr update --all --self
tlmgr: package repository https://mirror.mwt.me/ctan/systems/texlive/tlnet (verified)
tlmgr install: package already present: texlive-scripts
! Package fontspec Error: The font "Arial" cannot be found.

! kpathsea: Running mktextfm Arial
! /home/ubuntu/.TinyTeX/texmf-dist/web2c/mktexnam: Could not map source abbreviation  for Arial.
! /home/ubuntu/.TinyTeX/texmf-dist/web2c/mktexnam: Need to update ?
! mktextfm: Running mf-nowin -progname=mf \mode:=ljfour; mag:=1; ; nonstopmode; input Arial
! This is METAFONT, Version 2.71828182 (TeX Live 2023) (preloaded base=mf)

! /home/ubuntu/.TinyTeX/texmf-dist/web2c/mktexnam: Could not map source abbreviation  for Arial.
! /home/ubuntu/.TinyTeX/texmf-dist/web2c/mktexnam: Need to update ?
! mktextfm: Running mf-nowin -progname=mf \mode:=ljfour; mag:=1; ; nonstopmode; input Arial
! This is METAFONT, Version 2.71828182 (TeX Live 2023) (preloaded base=mf)

! /home/ubuntu/.TinyTeX/texmf-dist/web2c/mktexnam: Need to update ?
! mktextfm: Running mf-nowin -progname=mf \mode:=ljfour; mag:=1; ; nonstopmode; input Arial
! This is METAFONT, Version 2.71828182 (TeX Live 2023) (preloaded base=mf)

! mktextfm: Running mf-nowin -progname=mf \mode:=ljfour; mag:=1; ; nonstopmode; input Arial
! This is METAFONT, Version 2.71828182 (TeX Live 2023) (preloaded base=mf)

! This is METAFONT, Version 2.71828182 (TeX Live 2023) (preloaded base=mf)

! kpathsea: Running mktexmf Arial

! ! I can't find file `Arial'.
! <*> ...=ljfour; mag:=1; ; nonstopmode; input Arial

! <*> ...=ljfour; mag:=1; ; nonstopmode; input Arial

! Please type another input file name
! ! Emergency stop.
! <*> ...=ljfour; mag:=1; ; nonstopmode; input Arial

! ! Emergency stop.
! <*> ...=ljfour; mag:=1; ; nonstopmode; input Arial

! <*> ...=ljfour; mag:=1; ; nonstopmode; input Arial

! Transcript written on mfput.log.

! grep: Arial.log: No such file or directory

! mktextfm: `mf-nowin -progname=mf \mode:=ljfour; mag:=1; ; nonstopmode; input Arial' failed to make Arial.tfm.

! kpathsea: Appending font creation commands to missfont.log.

Error: LaTeX failed to compile commercial-report_rm2_2_with_comment.tex. See https://yihui.org/tinytex/r/#debugging for debugging tips. See commercial-report_rm2_2_with_comment.log for more info.
Execution halted

No LaTeX installation detected (LaTeX is required to create PDF output). You should install a LaTeX distribution for your platform: https://www.latex-project.org/get/

  If you are not sure, you may install TinyTeX in R: tinytex::install_tinytex()

  Otherwise consider MiKTeX on Windows - http://miktex.org

  MacTeX on macOS - https://tug.org/mactex/
  (NOTE: Download with Safari rather than Chrome _strongly_ recommended)

  Linux: Use system package manager
