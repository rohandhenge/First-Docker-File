# 🚀 My First Dockerfile – Nginx on Ubuntu

This project demonstrates how to create a **custom Docker image** using **Ubuntu** as the base image, install **Nginx**, and serve a simple HTML page using Docker.

This is my **first Dockerfile** and part of my **AWS / DevOps learning journey**.

---

## 📌 Project Overview

- Base Image: **Ubuntu (latest)**
- Web Server: **Nginx**
- Custom HTML page created during image build
- Docker image built using **Docker BuildKit**
- Image Name: `nginx-ubuntu`

---

## 🛠️ Dockerfile

```dockerfile
FROM ubuntu:latest

RUN apt update -y
RUN apt install nginx -y

WORKDIR /var/www/html/

RUN touch index.html
RUN echo "<h1>This is my first Dockerfile</h1>" > index.html

CMD ["nginx", "-g", "daemon off;"]

⚙️ Build the Docker Image

Go to the directory where the Dockerfile exists:

cd /home/ec2-user


Build the image:

docker build -t nginx-ubuntu .


Verify image creation:

docker images

▶️ Run the Docker Container
docker run -d -p 80:80 nginx-ubuntu
```
![](./img/commads%20first%20page.png)

![](./img/second%20page.png)

Explanation:

-d → Detached mode -p 80:80 → Host port 80 mapped to container port 80

🌐 Access the Application

Open browser and visit:

http://<3.111.40.113>


Output:

This is my first Dockerfile

![](./img/output.png)


📦 Docker Commands Used

Check running containers:

docker ps


Check all containers:

docker ps -a


Stop container:

docker stop <container_id>


Remove container:

docker rm -f <container_id>




🎯 Learning Outcome

Learned Dockerfile structure

Built custom Docker image

Installed Nginx inside container

Served HTML page using Docker

Understood container lifecycle commands


👨‍💻 Author

Rohan Ramesh Dhenge
AWS & DevOps Learner