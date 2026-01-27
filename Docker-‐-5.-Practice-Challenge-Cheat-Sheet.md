**Here’s a compact Docker cheat sheet you can keep handy while practicing—summarizing the 7‑day challenges with the most important commands and one reference link per day.**  

---

# 🐳 Docker 7‑Day Cheat Sheet

## Day 1: Installation & First Run
- Check version:  
  ```bash
  docker --version
  ```
- Run test container:  
  ```bash
  docker run hello-world
  ```
- List images:  
  ```bash
  docker images
  ```
**Reference:** Docker Hello World [[(docs.docker.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fdocs.docker.com%2Fget-started%2F%22)](https://www.bing.com/search?q="https%3A%2F%2Fdocs.docker.com%2Fget-started%2F")

---

## Day 2: Exploring Images
- Pull images:  
  ```bash
  docker pull ubuntu
  docker pull alpine
  ```
- Run interactively:  
  ```bash
  docker run -it ubuntu bash
  docker run -it alpine sh
  ```
**Reference:** Docker Official Images [[(hub.docker.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fhub.docker.com%2Fsearch%3Fq%3D%26type%3Dimage%22)](https://www.bing.com/search?q="https%3A%2F%2Fhub.docker.com%2Fsearch%3Fq%3D%26type%3Dimage")

---

## Day 3: Managing Containers
- Run in background:  
  ```bash
  docker run -d ubuntu sleep 1000
  ```
- Stop container:  
  ```bash
  docker stop <id>
  ```
- Remove container:  
  ```bash
  docker rm <id>
  ```
- Restart:  
  ```bash
  docker start <id>
  ```
**Reference:** Manage Containers [[(docs.docker.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fdocs.docker.com%2Fengine%2Freference%2Fcommandline%2Fcontainer%2F%22)](https://www.bing.com/search?q="https%3A%2F%2Fdocs.docker.com%2Fengine%2Freference%2Fcommandline%2Fcontainer%2F")

---

## Day 4: Building Your Own Image
- Create `Dockerfile`:  
  ```dockerfile
  FROM python:3.10-slim
  COPY app.py /app.py
  CMD ["python", "/app.py"]
  ```
- Build image:  
  ```bash
  docker build -t my-python-app .
  ```
- Run:  
  ```bash
  docker run my-python-app
  ```
**Reference:** Dockerfile Guide [[(docs.docker.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fdocs.docker.com%2Fengine%2Freference%2Fbuilder%2F%22)](https://www.bing.com/search?q="https%3A%2F%2Fdocs.docker.com%2Fengine%2Freference%2Fbuilder%2F")

---

## Day 5: Volumes & Data Persistence
- Run with volume:  
  ```bash
  docker run -v $(pwd):/data -it ubuntu bash
  ```
- Inside container:  
  ```bash
  echo "Hello Docker" > /data/test.txt
  ```
**Reference:** [[Docker Storage](https://docs.docker.com/storage/)](https://docs.docker.com/storage/)

---

## Day 6: Networking & Multi‑Container Apps
- Create network:  
  ```bash
  docker network create my-net
  ```
- Run Nginx:  
  ```bash
  docker run -d --name web --network my-net nginx
  ```
- Ping from BusyBox:  
  ```bash
  docker run -it --rm --network my-net busybox ping web
  ```
- Expose Nginx:  
  ```bash
  docker run -d -p 8080:80 nginx
  ```
**Reference:** [[Docker Networking](https://docs.docker.com/network/)](https://docs.docker.com/network/)

---

## Day 7: Docker Compose Basics
- Install plugin:  
  ```bash
  sudo apt install docker-compose-plugin
  ```
- `docker-compose.yml`:  
  ```yaml
  version: "3.9"
  services:
    web:
      image: nginx
      ports:
        - "8080:80"
    redis:
      image: redis
      ports:
        - "6379:6379"
  ```
- Run:  
  ```bash
  docker compose up -d
  docker compose down
  ```
**Reference:** [[Docker Compose](https://docs.docker.com/compose/)](https://docs.docker.com/compose/)

---

✅ This cheat sheet condenses your 7‑day roadmap into quick commands and links.  

Would you like me to **add a reflection journal template alongside this cheat sheet** so you can jot down what you learned each day?