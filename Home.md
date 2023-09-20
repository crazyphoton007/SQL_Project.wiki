#!/bin/bash

echo "ubuntu    ALL=NOPASSWD: ALL" | sudo tee -a /etc/sudoers
sudo apt-get update
sudo apt-get install build-essential -y
R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex'))"
R --no-save -e "remotes::install_github('cvarrichio/rowr')"
