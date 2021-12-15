<h1>Deploying a Java Web Application On An Nginx Web Server Using Maven</h1>

<h2>Plans</h2>
Initial deploy complete
URL added, Subdomains Setup, Certbot executed, Dual Deploy Implemented, all by Dec. 10th

<h2>Updating Deployment</h2>

Deploy Weekly releases for grading
Verify deployment by 10 PM before submitting build to Mortensen

<details>
<summary>pull project</summary>
<br>
git pull
</details>

<details>
<summary>rebuild project</summary>
<br>
mvn -N io.takari:maven:wrapper
./mvnw package
</details>

<details>
<summary>restart code service</summary>
<br>
sudo systemctl restart m222.service \n
sudo systemctl status m222.service
</details>

<details>
<summary>restart homesite service</summary>
<br>
sudo systemctl restart nginx.service \n
sudo systemctl status nginx.service
</details>


<h3>Hardware Setup Process</h3>

<details>
<summary>Choosing a method of deployment</summary>
<br>
I chose to use an old laptop that was originally running Windows 8. It was power efficient and relatively small.
</details>

<details>
<summary>Choosing an Operating System and Installing it</summary>
<br>
I chose to use Ubuntu because I have Prior experience using it and setting it up. It is easy to use and very similar to Raspbian OS. I downloaded Rufus and used it to burn a ubuntu ISO into a USB Flash Drive. I then used the USB installation key to reformat the drive for Ubuntu.
</details>

<details>
<summary>Why I chose to use this method</summary>
<br>
I went through this entire process because at the time it seemed easier than setting up an EC2 instance in AWS. I also didn't want to buy a raspberry pi at the time.
</details>

<h2>Java Web App Setup</h2>

<details>
<summary>Clone the Repo</summary>
<br>
git clone https://github.com/zenxha/m22-2-social-credit-farmers.git.
</details>

<details>
<summary>Repo Setup and Initial Build Test</summary>
<br>
This is how I set up our deployment.
</details>