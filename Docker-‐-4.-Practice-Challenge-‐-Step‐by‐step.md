**Here’s a complete step‑by‑step guide for working through each of your Docker practice challenges, with authoritative references so you can dive deeper.**  

---

# 🏋️ Step‑by‑Step Instructions for Docker Challenges

## Day 1: Installation & First Run
1. Verify Docker is installed:  
   ```bash
   docker --version
   ```
2. Run the test container:  
   ```bash
   docker run hello-world
   ```
3. Run it again and notice it’s faster (because the image is cached locally).  
4. Check images:  
   ```bash
   docker images
   ```
  🔗 Reference: Docker Hello World image [[(hub.docker.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fhub.docker.com%2F_%2Fhello-world%22)](https://www.bing.com/search?q="https%3A%2F%2Fhub.docker.com%2F_%2Fhello-world")  

---

## Day 2: Exploring Images
1. Pull Ubuntu and Alpine images:  
   ```bash
   docker pull ubuntu
   docker pull alpine
   ```
2. Run Ubuntu interactively:  
   ```bash
   docker run -it ubuntu bash
   ```
3. Run Alpine interactively:  
   ```bash
   docker run -it alpine sh
   ```
4. Compare available commands (`ls`, `pwd`, `apt`, etc.).  
🔗 Reference: Using Alpine in Docker [[(docs.docker.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fdocs.docker.com%2Fdevelop%2Fdevelop-images%2Fdockerfile_best-practices%2F%23use-alpine%22)](https://www.bing.com/search?q="https%3A%2F%2Fdocs.docker.com%2Fdevelop%2Fdevelop-images%2Fdockerfile_best-practices%2F%23use-alpine")  

---

## Day 3: Managing Containers
1. Start three containers in background:  
   ```bash
   docker run -d ubuntu sleep 1000
   docker run -d ubuntu sleep 1000
   docker run -d ubuntu sleep 1000
   ```
2. List running containers:  
   ```bash
   docker ps
   ```
3. Stop one:  
   ```bash
   docker stop <container_id>
   ```
4. Remove another:  
   ```bash
   docker rm <container_id>
   ```
5. Restart a stopped container:  
   ```bash
   docker start <container_id>
   ```
  🔗 Reference: Stopping and removing containers [[(baeldung.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fwww.baeldung.com%2Fops%2Fdocker-stop-delete-container%22)](https://www.bing.com/search?q="https%3A%2F%2Fwww.baeldung.com%2Fops%2Fdocker-stop-delete-container")  

---

## Day 4: Building Your Own Image
1. Create `app.py`:  
   ```python
   import datetime
   print("Today is", datetime.date.today())
   ```
2. Create `Dockerfile`:  
   ```dockerfile
   FROM python:3.10-slim
   COPY app.py /app.py
   CMD ["python", "/app.py"]
   ```
3. Build image:  
   ```bash
   docker build -t my-python-app .
   ```
4. Run it:  
   ```bash
   docker run my-python-app
   ```
  🔗 Reference: Dockerfile basics [[(docs.docker.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fdocs.docker.com%2Fget-started%2F02_our_app%2F%22)](https://www.bing.com/search?q="https%3A%2F%2Fdocs.docker.com%2Fget-started%2F02_our_app%2F")  

---

## Day 5: Volumes & Data Persistence
1. Run a container with a bind mount:  
   ```bash
   docker run -v $(pwd):/data -it ubuntu bash
   ```
2. Inside container:  
   ```bash
   echo "Hello Docker" > /data/test.txt
   ```
3. Exit and check file exists on host.  
4. Delete container and confirm file persists.  
🔗 Reference: [[Persisting container data](https://docs.docker.com/storage/)](https://docs.docker.com/storage/)  

---

## Day 6: Networking & Multi‑Container Apps
1. Create a user‑defined network:  
   ```bash
   docker network create my-net
   ```
2. Run Nginx on that network:  
   ```bash
   docker run -d --name web --network my-net nginx
   ```
3. Run BusyBox and ping Nginx:  
   ```bash
   docker run -it --rm --network my-net busybox
   ping web
   ```
4. Expose Nginx:  
   ```bash
   docker run -d -p 8080:80 nginx
   ```
5. Visit `http://localhost:8080`.  
🔗 Reference: [[Docker networking overview](https://docs.docker.com/network/)](https://docs.docker.com/network/)  

---

## Day 7: Docker Compose Basics
1. Install Compose plugin:  
   ```bash
   sudo apt install docker-compose-plugin
   ```
2. Create `docker-compose.yml`:  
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
3. Run services:  
   ```bash
   docker compose up -d
   ```
4. Verify:  
   ```bash
   docker compose ps
   ```
5. Stop and clean up:  
   ```bash
   docker compose down
   ```
  🔗 Reference: [[Docker Compose getting started](https://docs.docker.com/compose/)](https://docs.docker.com/compose/)  

---

✅ By following these steps, you’ll complete each challenge and reinforce your Docker skills.  

Would you like me to **bundle these into a printable “cheat sheet” format** (commands + references in one compact page) so you can keep it handy while practicing?