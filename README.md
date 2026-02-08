# 🚀 Dockerized Portfolio Website

![Docker](https://img.shields.io/badge/Docker-Containerized-blue)
![Nginx](https://img.shields.io/badge/Nginx-Web_Server-green)
![Status](https://img.shields.io/badge/Status-Active-success)

A containerized version of my personal portfolio website built using HTML and CSS, served through Nginx inside a Docker container. This project demonstrates practical understanding of Docker image creation, container lifecycle, and port mapping.

---

## 📌 Project Overview

This project focuses on:

* **Containerizing** a static portfolio website.
* Using **Nginx** as a lightweight, production-ready web server.
* Writing a custom **Dockerfile**.
* Building and running **Docker images** locally.
* Understanding **container networking** and port mapping.

---

## 🛠 Tech Stack

* **Frontend:** HTML5, CSS3
* **Containerization:** Docker
* **Web Server:** Nginx (`nginx:alpine`)

---

## 📂 Project Structure

```text
portfolio-dockerized/
│
├── index.html          # Main entry point
├── Dockerfile          # Docker configuration
├── .dockerignore       # Files to exclude from build
└── README.md           # Project documentation
```

## 🐳 Docker Implementation Details



* **Base Image:** Used `nginx:alpine` for a minimal footprint and security.
* **File Transfer:** Copied static files to `/usr/share/nginx/html`.
* **Exhibition:** Exposed port `80` inside the container.
* **Mapping:** Linked container port `80` to host port `8080`.
* **Lifecycle:** Tested full build → run → stop workflow.

---

## ▶️ How to Run Locally

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/IconicN1nja/portfolio-dockerized.git
```

### 2️⃣ Build the Docker Image
```bash
docker build -t portfolio-app .
```

### 3️⃣ Run the Container
```bash
docker build -t portfolio-app .docker run -d -p 8080:80 --name my-portfolio portfolio-app
```
### 4️⃣ Open in Browser
Visit [http://localhost:8080](http://localhost:8080) to view the site.

---

## 📚 Key Concepts Demonstrated

* **Images vs. Containers:** Understanding blueprints vs. running instances.
* **Layered Builds:** Efficient image creation using the Docker cache.
* **Port Forwarding:** Translating host traffic to containerized services.
* **Statelessness:** Serving static content through an immutable container.

---

## 🚀 Future Improvements

- [ ] **Cloud Deployment:** Host the container on AWS EC2.
- [ ] **Docker Hub:** Push the image to a public registry.
- [ ] **CI/CD:** Automate builds using GitHub Actions.
- [ ] **Security:** Implement HTTPS via a Certbot/Nginx reverse proxy.

---

## 📄 License

This project is created for learning and demonstration purposes.
