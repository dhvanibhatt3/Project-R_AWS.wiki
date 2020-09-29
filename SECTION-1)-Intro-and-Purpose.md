* Project Description:
This is a Ruby on Rails application that implements a Photo Sharing site. Data for comments pre entered into a SQL-Lite database. Photos are stored in S3 bucket. Which are referenced inside database entries. Docker container created for the project. Which is deployed on AWS EC2.


* URL for EC2 instance creation 


* Steps for Docker Container
1. Create docker file in PhotiSiteApp
2. Build docker image and push to dockerhub

Commands for that:
1. docker build -t photosite . 
2. docker tag photosite dhvanibhatt3/photo-site-app-1
3. docker login --username=dhvanibhatt3
4. docker push photosite dhvanibhatt3/photo-site-app-1

Screenshots of docker container:-

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/1.png)

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/2.png)

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/3.png)

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/4.png)

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/5.png)