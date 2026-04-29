# Docker - Practical Test MCQs  
### Containerization, Deployment, and Cloud Delivery  
  
---  
  
> **Instructions to Students**  
>  
> - This is a hands-on practical test.  
> - Read each scenario carefully before typing any command.  
> - Write your commands and observations in the answer sheet provided separately.  
> - You may use `docker --help` or `docker <command> --help` if you are stuck on syntax. Do not use Google or any external resource.  
> - For MCQ questions, circle or write the correct option letter in your answer sheet.  
> - Wherever a Docker Hub username is needed, use your own Docker Hub account.  
> - All web application code is provided inside the test. Type it exactly as shown.  
> - Work independently. All the best!  
  
---  
  
## Section A: MCQ — Core Docker Concepts  
  
Choose the correct answer for each question. Write the option letter in your answer sheet.  
  
---  
  
**Q1.** Nitesh runs the following command:  
  
```bash  
docker run -d -p 3000:80 --name myapp nginx  
```  
  
Which of the following correctly describes what happens?  
  
- A) nginx starts and blocks the terminal. The container is accessible on port 80 of the host.  
- B) nginx starts in the background. The container is accessible on port 3000 of the host.  
- C) nginx starts in the background. The container is accessible on port 80 of the host.  
- D) The command fails because nginx does not support port 3000.  
  
---  
  
**Q2.** Ramesh runs `docker ps` and sees an empty list. He then runs `docker ps -a` and sees 3 containers. What does this mean?  
  
- A) All 3 containers are running but hidden from the default view.  
- B) All 3 containers are stopped. `docker ps` shows only running containers.  
- C) The containers were deleted. `docker ps -a` shows deleted containers.  
- D) `docker ps -a` shows containers from all Docker users on the system.  
  
---  
  
**Q3.** Suresh has built a Docker image called `railway-app:v1`. He wants to push it to his Docker Hub account with username `suresh123`. Which command correctly tags the image before pushing?  
  
- A) `docker push suresh123/railway-app:v1`  
- B) `docker tag railway-app suresh123/railway-app:v1`  
- C) `docker tag railway-app:v1 suresh123/railway-app:v1`  
- D) `docker label railway-app:v1 suresh123/railway-app:v1`  
  
---  
  
**Q4.** Mahesh runs `docker stop mycontainer` but the container does not stop immediately. After 10 seconds it stops. Why?  
  
- A) `docker stop` always waits exactly 10 seconds before doing anything.  
- B) `docker stop` sends SIGTERM first, waits 10 seconds for graceful shutdown, then sends SIGKILL.  
- C) `docker stop` sends SIGKILL and waits 10 seconds for the process to clean up.  
- D) The container is running a protected process that ignores stop commands.  
  
---  
  
**Q5.** Dinesh wants to go inside a running container named `zomato-app` and look at files. Which command is correct?  
  
- A) `docker run -it zomato-app bash`  
- B) `docker attach zomato-app`  
- C) `docker exec -it zomato-app sh`  
- D) `docker enter zomato-app`  
  
---  
  
**Q6.** Kamlesh writes the following Dockerfile:  
  
```dockerfile  
FROM nginx:alpine  
RUN rm -rf /usr/share/nginx/html/*  
COPY index.html /usr/share/nginx/html/  
EXPOSE 80  
CMD ["nginx", "-g", "daemon off;"]  
```  
  
Why is `daemon off;` used in the CMD instruction?  
  
- A) It disables nginx logging to keep the container lightweight.  
- B) It runs nginx in the foreground so Docker does not think the process has exited and stop the container.  
- C) It prevents unauthorized access to the nginx configuration.  
- D) It is required only when using alpine images, not on other base images.  
  
---  
  
**Q7.** Himesh has a `docker-compose.yml` with two services: `booking-app` on port `8001` and `status-app` on port `8002`. He runs `docker-compose up -d`. What happens?  
  
- A) Only the first service defined in the file starts.  
- B) Both services start but share the same port.  
- C) Both services start as separate containers in the background, accessible on their respective ports.  
- D) The command fails because two services cannot run at the same time.  
  
---  
  
**Q8.** Jitesh made changes to his Dockerfile and runs `docker-compose up -d` again. He notices the old container is still running with the old image. What should he run to rebuild and apply the changes?  
  
- A) `docker-compose restart`  
- B) `docker-compose up -d --build`  
- C) `docker-compose rebuild`  
- D) `docker-compose apply`  
  
---  
  
**Q9.** Ratnesh runs `docker pull nginx:alpine` and then `docker pull nginx`. He checks `docker images` and sees two separate entries. Why are they listed separately?  
  
- A) `nginx` and `nginx:alpine` are the same image with different names.  
- B) They are different images. `nginx` pulls `nginx:latest` which is Debian-based and larger. `nginx:alpine` is Alpine-based and much smaller.  
- C) Docker always creates duplicates when you pull the same image twice.  
- D) `nginx:alpine` is a test version. `nginx:latest` is the production version.  
  
---  
  
**Q10.** Mukesh SSHes into an EC2 instance and tries to run `docker ps` without `sudo`. He gets a permission denied error. What is the most likely fix?  
  
- A) Reinstall Docker with root privileges.  
- B) Always use `sudo docker ps` on EC2.  
- C) Add the user to the `docker` group using `sudo usermod -aG docker ec2-user` and re-login.  
- D) Run `chmod 777 /var/run/docker.sock`.  
  
---  
  
*Docker Practical Test*