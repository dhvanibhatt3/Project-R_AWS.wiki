1)Launch instance in AWS EC2

2)Create docker file in Ruby Mine

3)Build and push docker image to dockerhub

->Commands:-
* docker build -t photosite
* docker tab photosite "user name"/"repositary name"
* docker login --username="username"
* docker push "username"/"repositary name"

4)Connect docker to AWS

->Commands:-
* sudo chmod 666 /var/run/docker.sock
* docker image ls
* docker login --username=="username"
* Password:"password"
* docker run -rm -p 3000:3000 "Image ID"

5)Connect ROR to AWS

->Commands:-
* scp -i "key" PhotoSiteApp.zip "ubuntu id":/home/ubuntu
* cd PhotoSiteApp
* rails server -b 0.0.0.0 -p 3000 -e devlopment 

# **Screenshots of Launch Instance:-**

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/6.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/7.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/8.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/9.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/10.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/11.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/12.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/13.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/14.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/15.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/16.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/17.png)

# **Screenshots of build and push docker image:-**
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/1.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/2.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/3.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/4.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/5.png)

# **Screenshots of connect docker to AWS:-**

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/18.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/19.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/20.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/21.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/22.png)

# **Screenshot of connect Rails application to EC2:-**

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/23.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/24.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/25.png)

# **Screenshots of S3 bucket:-**

![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/S3-1.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/S3-2.png)
![](https://github.com/dhvanibhatt3/Project-R_AWS/blob/master/screenshots/S3-3.png)


