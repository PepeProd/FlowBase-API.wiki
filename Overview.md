# Flowbase API
Flowbase's API is a .NET core 2.0 Web API project. You're looking at the repo. 

## Environment URIs

- TEST: http://flowbase-api-lb-1387389396.us-east-2.elb.amazonaws.com/chemicals
- QA:
- PROD:

## AWS Information
I'll fill this out later...

### ECS
Amazon ECS is the EC2 Container Service, and contains the GUI for 'Clusters, Task Definitions, and Repositories'. This is where we actually deploy our containers.

### EC2
Amazon EC2 is where the actual resources live - such as the EC2 instance, the Load Balancer, the Target Groups, etc.

## Docker config
FlowbaseAPI is a dockerized project, and is deployed to AWS as a container. The docker configuration can be viewed in /Dockerfile. Basically - it uses the microsoft/aspnetcore-build:2.0 image as it's base, then builds the project and publishes the FlowBaseAPI.dll using the new source code.

### Building the container
The AWS environment uses it's own docker image repo. At the moment, we need to update this image every time we update the code. **I have gotta find a way to change this**. Anyways, to build and publish the image we need to do the following:

```
docker build -t 815277721839.dkr.ecr.us-east-2.amazonaws.com/flowbase-api:{0}.{1}.{2} .
```
- 0: Major revision
- 1: Minor revision
- 2: Bug fix / Source Code change

### Pushing the container to AWS
```
docker push 815277721839.dkr.ecr.us-east-2.amazonaws.com/flowbase-api:{0}.{1}.{2} 
```

AWS will probably demand you login.

```
aws ecr get-login
```

This command will return a bash command to you:

```
docker login -u AWS -p {0} -e none https://815277721839.dkr.ecr.us-east-2.amazonaws.com
```

Remove -e none and run:

```
docker login -u AWS -p {0} https://815277721839.dkr.ecr.us-east-2.amazonaws.com
```

Push again.

```
docker push 815277721839.dkr.ecr.us-east-2.amazonaws.com/flowbase-api:{0}.{1}.{2} 
```

## Deploy the new container using the AWS GUI
Steps to do the deployment:
- Verify image repo upload
- Create new Task Definition revision using the new image
- Update 'flowbase-api-service' to use the new Task Definition revision.
    - Set the old service's desired count to 0.
    - Delete the old service.
    - Create the new service using the new Task Definition revision.

**Need to figure out how to automate this via the API.** 