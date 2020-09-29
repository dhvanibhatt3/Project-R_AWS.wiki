1. Step-1 Launch Instance
2. Step-2 Download private key

3. Step-3 Commands for connect docker to AWS
   * sudo chmod 666 /var/run/docker.sock
   * docker image ls
   * docker login --username=dhvanibhatt3
   * docker run --rm -p 3000:3000 "image ID"

4. Step-4 Commands for connect ROR to AWS
   * ruby -v 
   * wget http://ftp.ruby-lang.org/pub/ruby/2.6/ruby-2.6.6.tar.gz
   * tar -xzvf ruby-2.6.6.tar.gz 
   * cd ruby-2.6.6/
   * ./configure
   * make
   * sudo make install
   * ruby -v
   * sudo gem install rails 
   * rails -v
   * pwd 
   * sudo gem update --system
   * sudo gem install bundler
   * cd PhotoSiteApp/
   * sudo bundler update --bundler 
   * scp -i ror.pem PhotoSiteApp.zip ubuntu@3.210.248.99:/home/ubuntu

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


