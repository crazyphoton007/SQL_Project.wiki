> library(aws.s3)
> library(tidyverse)
System has not been booted with systemd as init system (PID 1). Can't operate.
Failed to create bus connection: Host is down
── Attaching packages ───────────────────────────────────────────────────────────────────────────────────────────────────────────── tidyverse 1.2.1 ──
✔ tibble  3.0.3     ✔ purrr   0.3.2
✔ tidyr   1.1.2     ✔ dplyr   1.0.2
✔ readr   1.3.1     ✔ stringr 1.4.0
✔ tibble  3.0.3     ✔ forcats 0.4.0
Error: package or namespace load failed for ‘tidyverse’:
 .onAttach failed in attachNamespace() for 'tidyverse', details:
  call: value[[3L]](cond)
  error: Package ‘purrr’ version 0.3.5 cannot be unloaded:
 Error in unloadNamespace(package) : namespace ‘purrr’ is imported by ‘rstatix’, ‘ggpubr’, ‘usethis’, ‘broom’, ‘modelr’, ‘tidyr’ so cannot be unloaded
In addition: Warning message:
In system("timedatectl", intern = TRUE) :
  running command 'timedatectl' had status 1