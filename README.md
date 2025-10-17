# Simple ECS project running ECR image

AWS ECS is a fully managed container orchestration service that allows you to run Docker containers at scale. It eliminates the need to manage your own container orchestration infrastructure and provides a highly scalable, reliable, and secure environment for deploying and managing your applications.

AWS ECR is a private and secure storage service for your container images.

**STEPS:**

Log in to AWS and search for ECS. Select serverless (Fargate) and give it a name.

![alt text](images/img-1.png)

Now we need a docker image to use in our ECS (lets use the Dockerfile in the repository), so now lets upload the docker image and upload it in on ECR to be accessible.

(Ensure that you have docker installed and setup on your device, also navigate to where the Dockerfile is on your terminal)

On ECR, create a simple repository and keep the default setup, select create and now you should see a ‘View push commands’ and these instructions are what you need to enter in your terminal to have the docker image on the ECR. You should now see your docker image on ECR.

![alt text](images/img-2.png)

Now that we have our ECR image, we need to host it on ECS to do that we will need a ‘task definition’.

"**Task Definition**" (a JSON file). This specifies which container image to use, how much CPU and memory it needs, networking settings, and more.

On ECS, you should see task definition and click ‘create new task definition’

![alt text](images/img-3.png)

On task roles ensure, task execution role is on ‘create new role’ is selected, as we will be allowing cloudwatch to be accessible to the ECS so we can monitor it. This role also allows images to be pulled in from ECR.

This new role is automatically named `ecsTaskExecutionRole` and has the AWS-managed policy named `AmazonECSTaskExecutionRolePolicy` attached to it.

![alt text](images/img-4.png)

Now we are creating our container where our image will live, give it a name and you can **browse** for your image and make sure its the latest one, for port mappings our app will be live on port 3000 so enter that on port mappings, then scroll down and create 

![alt text](images/img-5.png)

The task definition is just simply a script that hasn't been ran yet but when selected on your specific cluster it will run based on configuration you set on it.

Now the task definition is active, we need to ‘**RUN TASK’** under **deploy** tab, click on it and simply select your existing cluster and leave the rest of the options as default.

![alt text](images/img-6.png)

After a few minutes, go to your cluster scroll down and select **Tasks** tab and you should see it running.

![alt text](images/img-7.png)

Now the app is live but we need to make it accessible to the world, on the task thats running select it, select Networking Tab and choose the security group. As by default it doesn’t allow any incoming traffic to the internet for our port so it needs to be modified to allow port 3000.

![alt text](images/img-8.png)

Select edit inbound rules and allow port 3000 from anywhere (as best practice we can also only allow your specific IP address)

![alt text](images/img-9.png)

Now copy the Public IP address on the Networking tab and type http://<your-public-ip>:3000 on the internet, now the app should be visible.

![alt text](images/img-10.png)

**Ensure to delete everything created to avoid incurring costs**

As we expand on these projects, we will make the website live using a load balancer this is so we have a stable IP address if our instance went down.