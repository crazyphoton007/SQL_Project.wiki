pkg_versions <- as.list(installed.packages()[,"Version"])
names(pkg_versions) <- rownames(installed.packages())
