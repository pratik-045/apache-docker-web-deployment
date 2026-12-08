# Apache Web Server Deployment Using Docker

## 📌 Project Overview
In this project, I deployed a custom HTML website using Docker and Apache HTTP Server (httpd).

The main goal was to understand Docker container management, port mapping, and deploying a website inside a container.

## 🛠️ Technologies Used
- Docker
- Apache HTTP Server (httpd)
- Ubuntu Linux
- HTML

## ⚙️ Project Configuration

| Component | Details |
|---|---|
| Docker Image | httpd |
| Container Name | pratik-apache-server |
| Host Port | 8085 |
| Container Port | 80 |
| Website File | index.html |

## 🚀 Implementation Steps

1. Pulled the official Apache Docker image using `docker pull httpd`.
2. Created and started the Apache container.
3. Configured port mapping using `-p 8085:80`.
4. Created a custom HTML website.
5. Copied the HTML file into the container using `docker cp`.
6. Accessed the website through the browser.

## 💻 Docker Commands Used

```bash
docker pull httpd

docker run -d --name pratik-apache-server -p 8085:80 httpd

docker ps

docker cp index.html pratik-apache-server:/usr/local/apache2/htdocs/index.html

docker logs pratik-apache-server
```

## 🌐 Website Access

Open in browser:

`http://localhost:8085`

## 📚 What I Learned

- Understanding Docker Images and Containers
- Pulling images from Docker Hub
- Creating and managing containers
- Docker port mapping
- Copying files into containers using `docker cp`
- Deploying a custom website using Apache

## 📸 Project Screenshots

Add your browser screenshot here.

## 👨‍💻 Author

**Pratik Gorule**

Currently Learning: AWS | Linux | Docker | DevOps
