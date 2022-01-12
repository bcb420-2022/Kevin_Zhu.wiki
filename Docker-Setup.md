# Objectives
Install [Docker](https://www.docker.com/products/docker-desktop). Run the necessary commands and set up the Container using the course image. 

Time estimated: 2 h; taken 1.5 h;
Date started: 2022-01-11; completed: 2022-01-11

# Progress
* Downloaded [Docker](https://www.docker.com/products/docker-desktop) and installed it on my local machine. 
* BCB420 container was launched using the following command:<br>
`docker run -e PASSWORD=changeit --rm -v $(pwd):/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`
* Note that the cod only worked with `winter2022` rather than `winter2021` as listed in the [instructions](https://bcb420-2022.github.io/R_basics/r-install.html#r_docker). I also needed to make sure that my previous directories did not contain any spaces (it is good practice in the future to leave spaces out of any directory names).
* I opened the container in my browser using localhost:8787. The credentials rstudio/changeit allowed me to login. 
* After logging in, I could interface with an RStudio window. I created a test R script `docker_test.R` and saved it in the `projects` directory. This allowed me to see the file on my local directory. 

# Results
* The installation process for Docker seems relatively simple and it is very convenient to have all the necessary prerequisites at hand without needing to worry about conflicts with my other projects. 

# Conclusions
* Docker allows for consistency between bioinformaticians, and it is used prevalently in the field in order for results to be fairly recreated and compared. I will be using this software for the other assignments in this course, so it is good to be formally introduced to it. 

# References
Steipe, B., & Isserlin, R. (2021). Chapter 2 Installing R and RStudio. https://bcb420-2021.github.io/General_course_prep/wiki.html. 

Quercus (2022). Account Setup. https://q.utoronto.ca/courses/248455/assignments/758012. 

