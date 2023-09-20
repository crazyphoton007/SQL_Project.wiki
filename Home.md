sudo apt-get install -y libfreetype6-dev libharfbuzz-dev libfribidi-dev libpng-dev libtiff5-dev libjpeg-dev


R --no-save -e "install.packages('systemfonts', type='source')"


R --no-save -e "install.packages(c('svglite', 'kableExtra'))"
