
# Deployment Update Procedure
* If project is running, stop running project from spring boot by doing command ctrl+C
* Also stop running nginx by doing the command sudo systemctl stop nginx
* Then do a sudo git pull in your directory
* Once it pulls your lastest project, run sudo mvn package
* It will load up your jar file
* Copy the jar file that was created by the mvn package and run the command sudo java -jar /home/pi/usb-c/target/serving-web-content-0.0.1-SNAPSHOT.jar
* That will load up spring bootand then you can go back to your nginx and do a sudo systemctl start nginx
* Once you have completed all these steps your project should be running on your website successfully 
