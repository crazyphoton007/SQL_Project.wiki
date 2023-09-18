# Grant the ubuntu user sudo privileges without password.
RUN echo "ubuntu    ALL=NOPASSWD: ALL" >> /etc/sudoers

# Update the system repositories.
RUN sudo apt-get update

# Install build tools.
RUN sudo apt-get install build-essential -y

# Install R packages from CRAN.
RUN R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex'))"

# Force install the TinyTeX distribution.
RUN R --no-save -e "tinytex::install_tinytex(force = TRUE)"

# Install R package from GitHub.
RUN R --no-save -e "remotes::install_github('cvarrichio/rowr')"
