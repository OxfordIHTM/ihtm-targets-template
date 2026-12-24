## Load .env_user first if present otherwise load .env
if (file.exists(".env_user")) {
  try(readRenviron(".env_user"), silent = TRUE)
} else if (file.exists(".env")) { 
  try(readRenviron(".env"), silent = TRUE)
}

## Set repos options ----
options(
  repos = c(
    CRAN = "https://cloud.r-project.org",
    IHTM = "https://oxfordihtm.r-universe.dev"
  )
)

source("renv/activate.R")
