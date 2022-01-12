# Objectives
Install [Docker](https://www.docker.com/products/docker-desktop). Run the necessary commands and set up the Container using the course image. 

Time estimated: 2 h; taken 1.5 h;
Date started: 2022-01-11; completed: 2022-01-11

# Progress
* Downloaded [Docker](https://www.docker.com/products/docker-desktop) and installed it on my local machine. 
* BCB420 container was launched using the following command:<br>
`docker run -e PASSWORD=changeit --rm -v $(pwd):/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`
* Note that the cod only worked with `winter2022` rather than `winter2021` as listed in the [instructions](https://bcb420-2022.github.io/R_basics/r-install.html#r_docker).
* I opened the container in my browser using localhost:8787. The credentials rstudio/changeit allowed me to login. 
* 

# Results
* 

# Conclusions
* 

# References
Steipe, B., & Isserlin, R. (2021). Chapter 2 Installing R and RStudio. https://bcb420-2021.github.io/General_course_prep/wiki.html. 

Quercus (2022). Account Setup. https://q.utoronto.ca/courses/248455/assignments/758012. 

