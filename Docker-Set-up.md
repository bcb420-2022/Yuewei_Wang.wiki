# Docker Set up

## Objective
To set up the Docker and create a container for BCB420-2022.

<div class="time-estimate">
Time estimated:1 h; taken 1 h; date started: 2022-01-11; date completed: 2022-01-11
</div>

## Progress

1. Install Docker and run the container

> * run the command in terminal: `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`

> * open browser `localhost:8787` with username: _rstudio_ and password: _changeit_

> * the browser does not work on macOS system with M1 chip, but worked with intel chip

2. Create the first notebook

> created and save the `first_notebook_test.R` file.

## Conclusion and outlook

* Set up the docker for bcb420 docker image with intel chip local machine, but still cannot connect R server with M1 chip machine.

* Next: Working on the M1 chip machine setting up.

## Notes and References
Steipe, B. (2020). Chapter 2 Installing R and RStudio. BCB420 - Computational System Biology. Retrieved January 11, 2022, from https://bcb420-2021.github.io/R_basics/r-install.html#macos-linux