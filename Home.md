sudo apt-get update
sudo apt-get install -y libfontconfig1-dev

R --no-save -e "install.packages('systemfonts', type='source')"


R --no-save -e "install.packages(c('svglite', 'kableExtra'))"
