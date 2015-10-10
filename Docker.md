## Contents
* [What Is Docker?](#what-is-docker)
* [Terminology](#terminology)
* [How-To](#how-to)
* [Dockerhub](#dockerhub)
* [Containers In Depth](#containers-in-depth)
* [Changes to Business Processes and to Workflow](#flow-workflow-and-change-to-business-process)
* [boot2docker](#boot2docker)

## What Is Docker? 

Docker is an open platform for developers and sysadmins to build, ship, and run distributed applications. Consisting of Docker Engine, a portable, lightweight runtime and packaging tool, and Docker Hub, a cloud service for sharing applications and automating workflows, Docker allows apps to be assembled quickly from components and eliminates the friction between development, QA, and production environments. You can package the application in a "container," and ship it in that container.  The container then the same app run, unchanged, on laptops, data center VMs, and any cloud.

Docker is a framework for virtualizing containers.  Containers are Linux instances that hold applications.  Containers are long established practice e.g Solaris Zones and IBM LAPRs.  But such products were relatively hard to use.  Docker adds a wrapper around containers that makes them easy to consume. 

Docker base images have ‘layers’ of application added to the base image. The Union File System means that only the delta of the layer is added to the image. This dramatically reduces the space consumed by the operating system – its the same in every VM, why keep duplicating it in each VM (and then have the storage array de-duplicate it).


## Terminology
* Image:  Templates for containers.
* Container:  Linux instances that hold applications and that can be "shipped."
* Dockerfile
* DockerHub:  a repository for Docker images.  

## How-To
### Building an image

```
# Sample Dockerfile
FROM java:8
MAINTAINER philipford@masterpeaceltd.com
EXPOSE 8080
WORKDIR /usr/build/atm
CMD java -jar atmosphere-service.jar
ADD build/atmosphere-service.jar atmosphere-service.jar
```

## DockerHub
Once you build an image, you can push it to Dockerhub, from which you and others can **pull** it to build containers.

### Push images
1. Create an account
1. Login through docker on the command line
  * ``docker login``
  * Tag the image:  ``docker tag <your image id> <dockerhub user name>/<repo name>:<tag>``
    * For example:  ``docker tag 26684b6a5c4f pford68/atm_svc:111
    * Find the image ID, repository name, etc. from the ``docker images`` command.
1. ``docker push <dockerhub user name>/<repo name>``

## Automating Docker Deployment
TBD

## Containers In Depth
Docker is molded on the concept of shipping containers.  In fact, proponents often explain Docker in terms of the history of shipping.  Once, shippers sent their packages to a loading dock, where it was unloaded from its transportation, then loaded onto a ship, then unloaded from the ship at the next port, before being loaded again to be transported to the final destination.   Now cargo is now packed into standard shipping containers, which can be carried by truck, trains and ships. Crane operators now rapidly load and unload containers regardless of their contents, and contents of the container are never touched in transit. In other words, the shipping container encapsulates it’s contents. 

Containerization dramatically changed the ship industry.  Similarly we can package our application in a self-contained environment, where it has everything it needs to run, then export that container to another location--like an EC2 instance.

Containers have built-in and high value APIs for cloud orchestration. Hypervisors have lower quality APIs that have limited cloud orchestration value.  Containers have less overhead than VMs (both KVM & ESX) and generally faster than running the same application inside a hypervisor.  While there are many Linux container technologies, they all operate using the same principles of isolating an application space within an operating system.  And most Linux applications can run in side a Docker container.

Linux Containers (LXC) is a user-space interface to the Linux kernel containment features.
Through a powerful API and simple tools, it lets Linux users easily create and manage system or application containers.  Docker now uses its own container format called libcontainer.

Processes executing in a Docker container are isolated from processes running on the host OS or in other Docker containers. Nevertheless, all processes are executing in the same kernel. Docker leverages LXC to provide separate namespaces for containers, a technology that has been present in Linux kernels for 5+ years and considered fairly mature. It also uses Control Groups, which have been in the Linux kernel even longer, to implement resource auditing and limiting.  Docker harnesses the benefits of containerization for a focused purpose, namely the lightweight packaging and deployment of applications. 

Containers promote the idea of spreading applications across multiple containers.  This is partly because containers tend to be resource-constrained, by definition, but also because the deployment of containers is simple.  For example, it makes more sense to deploy HAProxy as a load balancer in a container then multiple Tomcat / Node instances for the applications. Spreading load across many small instances is well suited to cloud architectures where the peak performance of container can be constrained by overloading/oversubscription in the cloud provider.  Docker and its sister products don’t have any integration with legacy networking services. The use of traditional load balancers and proxies doesn’t make any sense in this system.

## Flow, Workflow and Change to Business Process
### Business Process
* Developers can build app in Docker container, then ship the container to a continuous integration servers (such as Jenkins).
* Developers can package the application into the operating system.
* Docker provides strong APIs that allow programmatic control. The API is core the what Docker does.
* Probably not optimal to use Puppet or Chef to build a Docker image.  (A topic that seems to come up a lot.)
* Some people use Ansible to automate Docker. 

### Workflow
Docker orchestration platforms are important for more sophisticated uses like resilience, fault tolerance, scaling etc through intelligent container placement in the infrastructure. (Approx. similar to cloud orchestration for hypervisor placement in OpenStack).  Orchestration systems like Decking, New Relic’s Centurion and Google’s Kubernetes all aim to help with the deployment and life cycle management of containers.


## boot2docker
This is needed to run Docker on Mac OS X.  Instructions for setting it up can be found [here](https://docs.docker.com/installation/mac/) and [here](http://viget.com/extend/how-to-use-docker-on-os-x-the-missing-guide), but in short you have to do the following:

1. Install VirtualBox
1. Install boot2docker.
1. Run ``boot2docker init``.  You only have to do this once.
1. Run ``boot2docker start`` to start the Docker daemon.  You will have to do that every time you reboot before you can use Docker locally.

Afterward you can use Docker commands as if you were running Linux.


## References
* https://github.com/wsargent/docker-cheat-sheet#dockerfile
* http://plainoldobjects.com/2014/11/16/deploying-spring-boot-based-microservices-with-docker/
* http://etherealmind.com/basics-docker-containers-hypervisors-coreos/