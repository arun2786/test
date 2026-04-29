# Docker - Practical Test  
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

  
## Section B: Docker Basics — Hands-On  
  
---  
  
### Task B1: Verify Your Docker Environment  
  
You are Ramesh, a fresher who has joined the DevOps team at Flipkart, Pune. Before starting any task, your team lead asks you to verify the Docker setup on your system.  
  
Do the following:  
  
1. Check the Docker version installed on your system.  
2. Display full system-wide Docker information. Note the number of containers and images in your answer sheet.  
3. List all Docker images currently on your system.  
4. List all containers — both running and stopped.  
5. Confirm Docker is running. If it is not, start it.  
  
---  
  
### Task B2: Pull, Run, Inspect, and Clean Up  
  
Suresh needs to practice the full container lifecycle from pulling an image to removing it.  
  
Do the following:  
  
1. Pull `nginx:latest` from Docker Hub.  
2. Pull `nginx:alpine` from Docker Hub.  
3. List all images and note the size difference between the two in your answer sheet.  
4. Run a container from `nginx:latest`. Name it `test-nginx`. Map host port `8080` to container port `80`. Run in detached mode.  
5. Visit `http://localhost:8080` in the browser. Note what you see in your answer sheet.  
6. View the last 5 lines of logs from `test-nginx`.  
7. Stop `test-nginx` using `docker stop`.  
8. List all containers and confirm the status of `test-nginx`.  
9. Run `docker kill` on `test-nginx`. Observe what happens and note it in your answer sheet.  
10. Remove `test-nginx` permanently.  
11. Run a new container from `nginx:alpine`. Name it `explore-nginx`. Map port `8081` to `80`. Run in detached mode.  
12. Execute an interactive shell inside `explore-nginx`. Once inside:  
    - Check who you are logged in as.  
    - List all files in `/usr/share/nginx/html/`.  
    - Display the contents of `index.html` inside the container.  
    - Exit the shell.  
13. Stop and remove `explore-nginx`.  
  
---  
  
## Section C: Dockerfile — Build Your Own Image  
  
---  
  
### Task C1: Create the Web Application  
  
Kamlesh is a frontend developer at Zomato, Chennai. He has been asked to build and containerize a food order status page.  
  
Create a folder called `zomato-status` in your home directory. Inside it, create the following three files exactly as shown.  
  
**index.html**  
  
```html  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>Zomato - Order Status</title>  
  <link rel="stylesheet" href="style.css">  
</head>  
<body>  
  <header>  
    <div class="logo">Zomato</div>  
    <p class="tagline">Delivering happiness to your doorstep</p>  
  </header>  
  <main>  
    <div class="order-card">  
      <h2>Order #ZMT-20250601</h2>  
      <p class="customer">Customer: Ramesh Kumar, Pune</p>  
      <div class="status-bar">  
        <div class="step done">Order Placed</div>  
        <div class="step done">Restaurant Confirmed</div>  
        <div class="step active">Out for Delivery</div>  
        <div class="step">Delivered</div>  
      </div>  
      <p class="eta">Estimated Arrival: 15 minutes</p>  
      <button onclick="refreshStatus()">Refresh Status</button>  
    </div>  
  </main>  
  <footer>  
    <p id="status-msg"></p>  
  </footer>  
  <script src="app.js"></script>  
</body>  
</html>  
```  
  
**style.css**  
  
```css  
* { box-sizing: border-box; margin: 0; padding: 0; }  
body {  
  font-family: Georgia, serif;  
  background: #fff5f5;  
  min-height: 100vh;  
  display: flex;  
  flex-direction: column;  
  align-items: center;  
}  
header {  
  background: #e23744;  
  width: 100%;  
  padding: 20px;  
  text-align: center;  
  color: white;  
}  
.logo { font-size: 2.5rem; font-weight: bold; letter-spacing: 2px; }  
.tagline { font-size: 0.9rem; margin-top: 4px; opacity: 0.85; }  
main { padding: 40px 20px; width: 100%; max-width: 650px; }  
.order-card {  
  background: white;  
  border-radius: 12px;  
  padding: 30px;  
  box-shadow: 0 4px 20px rgba(226,55,68,0.1);  
}  
.order-card h2 { color: #e23744; margin-bottom: 8px; }  
.customer { color: #555; margin-bottom: 24px; font-size: 0.95rem; }  
.status-bar {  
  display: flex;  
  justify-content: space-between;  
  margin-bottom: 24px;  
  gap: 8px;  
}  
.step {  
  flex: 1; text-align: center; padding: 10px 6px;  
  border-radius: 6px; font-size: 0.78rem;  
  background: #f0f0f0; color: #999;  
}  
.step.done { background: #d4edda; color: #2d6a4f; font-weight: bold; }  
.step.active { background: #e23744; color: white; font-weight: bold; }  
.eta { font-size: 0.95rem; color: #333; margin-bottom: 20px; }  
button {  
  background: #e23744; color: white; border: none;  
  padding: 12px 28px; border-radius: 6px;  
  font-size: 1rem; cursor: pointer;  
}  
footer { padding: 20px; font-size: 0.9rem; color: #888; min-height: 40px; }  
```  
  
**app.js**  
  
```javascript  
function refreshStatus() {  
  const messages = [  
    "Status updated: Your delivery partner is nearby.",  
    "Status updated: 5 minutes away.",  
    "Status updated: Arriving at your location.",  
  ];  
  const msg = messages[Math.floor(Math.random() * messages.length)];  
  document.getElementById("status-msg").textContent = msg;  
}  
```  
  
After creating all three files, verify the folder contains exactly three files by listing it.  
  
---  
  
### Task C2: Write the Dockerfile  
  
Inside the `zomato-status` folder, create a file called `Dockerfile` with the following exact content:  
  
```dockerfile  
FROM nginx:alpine  
  
LABEL maintainer="kamlesh@zomato.com"  
LABEL project="zomato-order-status"  
  
RUN rm -rf /usr/share/nginx/html/*  
  
COPY index.html /usr/share/nginx/html/  
COPY style.css /usr/share/nginx/html/  
COPY app.js /usr/share/nginx/html/  
  
EXPOSE 80  
  
CMD ["nginx", "-g", "daemon off;"]  
```  
  
---  
  
### Task C3: Build, Run, Verify, Tag, and Push  
  
Do the following:  
  
1. Build the Docker image from the Dockerfile. Tag it `zomato-status:v1`.  
2. Confirm the image is listed in `docker images`.  
3. Run a container from `zomato-status:v1`. Name it `zomato-app`. Map host port `9090` to container port `80`. Run in detached mode.  
4. Visit `http://localhost:9090` in the browser. Note what you see in your answer sheet. Click the Refresh Status button and note the message that appears.  
5. Execute a shell inside the running `zomato-app` container. Verify all three files exist in `/usr/share/nginx/html/`. Exit the shell.  
6. Stop and remove the `zomato-app` container.  
7. Log into Docker Hub from your terminal.  
8. Tag `zomato-status:v1` with your Docker Hub username as `your-dockerhub-username/zomato-status:v1`.  
9. Push the tagged image to Docker Hub.  
10. Verify on Docker Hub in the browser that the image is visible with the `v1` tag.  
11. Remove both the local `zomato-status:v1` and your tagged image.  
12. Pull your image back from Docker Hub.  
13. Run a container from the pulled image on port `9091`. Confirm the page loads in the browser.  
  
---  
  
## Section D: Docker Compose — Multi-Service Application  
  
---  
  
### Task D1: Create the Project Structure  
  
Himesh is working at Indian Railways IT department, Pune. The team is building a web portal with two separate pages. Each page will run in its own container. Docker Compose will manage both together.  
  
1. Create a folder called `railways-portal` in your home directory.  
2. Inside it, create two subfolders: `booking-app` and `status-app`.  
  
---  
  
### Task D2: Build the Booking App  
  
Inside `booking-app`, create the following three files:  
  
**index.html**  
  
```html  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Indian Railways - Ticket Booking</title>  
  <link rel="stylesheet" href="style.css">  
</head>  
<body>  
  <header>  
    <h1>Indian Railways</h1>  
    <p>Ticket Booking Portal</p>  
  </header>  
  <main>  
    <div class="card">  
      <h2>Book Your Train Ticket</h2>  
      <div class="field">  
        <label>From Station</label>  
        <input type="text" placeholder="e.g. Pune Junction">  
      </div>  
      <div class="field">  
        <label>To Station</label>  
        <input type="text" placeholder="e.g. Chennai Central">  
      </div>  
      <div class="field">  
        <label>Date of Travel</label>  
        <input type="date">  
      </div>  
      <button onclick="search()">Search Trains</button>  
      <p id="result"></p>  
    </div>  
  </main>  
  <script>  
    function search() {  
      document.getElementById("result").textContent =  
        "Showing available trains for your route.";  
    }  
  </script>  
</body>  
</html>  
```  
  
**style.css**  
  
```css  
body { font-family: Arial, sans-serif; background: #f0f4ff; margin: 0; padding: 0; }  
header { background: #003580; color: white; padding: 20px; text-align: center; }  
header h1 { margin: 0; font-size: 2rem; }  
main { display: flex; justify-content: center; padding: 40px 20px; }  
.card {  
  background: white; padding: 30px; border-radius: 10px;  
  box-shadow: 0 4px 16px rgba(0,53,128,0.1); width: 400px;  
}  
.card h2 { color: #003580; margin-bottom: 20px; }  
.field { margin-bottom: 16px; }  
label { display: block; font-size: 0.85rem; color: #555; margin-bottom: 6px; }  
input {  
  width: 100%; padding: 10px; border: 1px solid #ccc;  
  border-radius: 6px; font-size: 1rem;  
}  
button {  
  background: #003580; color: white; border: none;  
  padding: 12px 24px; border-radius: 6px;  
  font-size: 1rem; cursor: pointer; margin-top: 10px; width: 100%;  
}  
#result { margin-top: 14px; color: #003580; font-weight: bold; min-height: 20px; }  
```  
  
**Dockerfile**  
  
```dockerfile  
FROM nginx:alpine  
RUN rm -rf /usr/share/nginx/html/*  
COPY index.html /usr/share/nginx/html/  
COPY style.css /usr/share/nginx/html/  
EXPOSE 80  
CMD ["nginx", "-g", "daemon off;"]  
```  
  
---  
  
### Task D3: Build the Status App  
  
Inside `status-app`, create the following three files:  
  
**index.html**  
  
```html  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Indian Railways - Train Status</title>  
  <link rel="stylesheet" href="style.css">  
</head>  
<body>  
  <header>  
    <h1>Indian Railways</h1>  
    <p>Live Train Status</p>  
  </header>  
  <main>  
    <div class="card">  
      <h2>Check Train Status</h2>  
      <div class="field">  
        <label>Train Number</label>  
        <input type="text" placeholder="e.g. 12028">  
      </div>  
      <button onclick="checkStatus()">Check Status</button>  
      <div id="status-result"></div>  
    </div>  
  </main>  
  <script>  
    function checkStatus() {  
      const statuses = [  
        "Train 12028 is ON TIME. Current location: Pune Junction.",  
        "Train 12028 is DELAYED by 20 minutes. Current location: Daund.",  
        "Train 12028 is RUNNING EARLY by 5 minutes.",  
      ];  
      const s = statuses[Math.floor(Math.random() * statuses.length)];  
      document.getElementById("status-result").innerHTML =  
        "<p class='status'>" + s + "</p>";  
    }  
  </script>  
</body>  
</html>  
```  
  
**style.css**  
  
```css  
body { font-family: Arial, sans-serif; background: #fff8e1; margin: 0; padding: 0; }  
header { background: #b5451b; color: white; padding: 20px; text-align: center; }  
header h1 { margin: 0; font-size: 2rem; }  
main { display: flex; justify-content: center; padding: 40px 20px; }  
.card {  
  background: white; padding: 30px; border-radius: 10px;  
  box-shadow: 0 4px 16px rgba(181,69,27,0.1); width: 400px;  
}  
.card h2 { color: #b5451b; margin-bottom: 20px; }  
.field { margin-bottom: 16px; }  
label { display: block; font-size: 0.85rem; color: #555; margin-bottom: 6px; }  
input {  
  width: 100%; padding: 10px; border: 1px solid #ccc;  
  border-radius: 6px; font-size: 1rem;  
}  
button {  
  background: #b5451b; color: white; border: none;  
  padding: 12px 24px; border-radius: 6px;  
  font-size: 1rem; cursor: pointer; margin-top: 10px; width: 100%;  
}  
.status {  
  margin-top: 16px; font-weight: bold; color: #333;  
  padding: 12px; background: #fff8e1;  
  border-left: 4px solid #b5451b; border-radius: 4px;  
}  
```  
  
**Dockerfile**  
  
```dockerfile  
FROM nginx:alpine  
RUN rm -rf /usr/share/nginx/html/*  
COPY index.html /usr/share/nginx/html/  
COPY style.css /usr/share/nginx/html/  
EXPOSE 80  
CMD ["nginx", "-g", "daemon off;"]  
```  
  
---  
  
### Task D4: Write the Docker Compose File  
  
Inside `railways-portal`, create a file called `docker-compose.yml` with the following exact content:  
  
```yaml  
version: "3.8"  
  
services:  
  
  booking-app:  
    build: ./booking-app  
    container_name: railways-booking  
    ports:  
      - "8001:80"  
    restart: always  
  
  status-app:  
    build: ./status-app  
    container_name: railways-status  
    ports:  
      - "8002:80"  
    restart: always  
```  
  
---  
  
### Task D5: Run and Manage Docker Compose  
  
Do the following from inside the `railways-portal` folder:  
  
1. Verify the complete folder structure by listing `railways-portal` recursively before running anything.  
2. Build and start all services in detached mode using Docker Compose.  
3. List running services using the Docker Compose command.  
4. Confirm both containers are running using `docker ps`.  
5. Visit `http://localhost:8001` in the browser. The Ticket Booking page with the blue header should be visible. Note it in your answer sheet.  
6. Visit `http://localhost:8002` in the browser. The Train Status page with the red-brown header should be visible. Note it in your answer sheet.  
7. View logs of the `booking-app` service only.  
8. View combined logs of all services.  
9. Stop all services without removing the containers.  
10. Start all services again and confirm both browser pages still work.  
11. Stop and remove all containers, networks, and built images created by Compose in a single command.  
12. Confirm with `docker ps -a` that no railways containers exist anymore.  
  
---  
  
## Section E: Git and Docker Together — Version the Project  
  
---  
  
### Task E1: Push the Zomato Project to GitHub  
  
Jitesh has been told that all Docker project code must be versioned on GitHub before deployment.  
  
Do the following inside the `zomato-status` folder:  
  
1. Initialize it as a Git repository.  
2. Create a `.gitignore` file and add `*.log` to it.  
3. Check the status. All files including the Dockerfile should appear as untracked.  
4. Add all files to the staging area.  
5. Commit with the message: `Initial commit: Zomato order status app with Dockerfile`  
6. On GitHub, create a new public repository named `zomato-status`. Do not initialize it with any files.  
7. Add the GitHub repository as the remote origin.  
8. Push the `main` branch to GitHub.  
9. Confirm on GitHub in the browser that `index.html`, `style.css`, `app.js`, and `Dockerfile` are all visible.  
  
---  
  
### Task E2: Update, Commit, Rebuild, and Redeploy Locally  
  
Ratnesh, the team lead, has reviewed the page and asked for a change. The customer name on the page must change from `Ramesh Kumar, Pune` to `Suresh Sharma, Chennai`.  
  
Do the following:  
  
1. Make the change to `index.html` using `sed`. Do not open any text editor.  
2. Confirm the change is in the file.  
3. Stage `index.html` and commit with the message: `Updated customer name for Chennai demo`  
4. Push the update to GitHub.  
5. Build a new Docker image from the updated code. Tag it `zomato-status:v2`.  
6. Run a container from `zomato-status:v2`. Name it `zomato-v2`. Map port `9092` to `80`. Run in detached mode.  
7. Visit `http://localhost:9092` in the browser and confirm the customer name now shows `Suresh Sharma, Chennai`.  
8. Tag `zomato-status:v2` with your Docker Hub username and push it to Docker Hub.  
9. Verify on Docker Hub that both `v1` and `v2` tags are now visible.  
10. Stop and remove the `zomato-v2` container.  
  
---  
  
## Section F: Deploy to AWS EC2  
  
---  
  
> **Note to Students**  
>  
> This section deploys your Dockerized application to a real cloud server on AWS EC2. Your trainer will provide the EC2 public IP address and the private key file `devops-key.pem`. Use the exact IP address given to you throughout this section.  
  
---  
  
### Task F1: Connect to the EC2 Instance  
  
Nitesh has been given SSH access to an AWS EC2 instance running Amazon Linux.  
  
Do the following on your local WSL terminal:  
  
1. The `devops-key.pem` file is in your home directory. Set the correct file permission on it so SSH accepts it.  
2. Connect to the EC2 instance using SSH. The username is `ec2-user`.  
3. Once connected, confirm you are on the EC2 instance by checking the hostname and current user.  
  
---  
  
### Task F2: Install Docker on EC2  
  
The EC2 instance is fresh. Docker is not installed.  
  
Do the following while connected to EC2:  
  
1. Update all system packages.  
2. Install Docker.  
3. Start the Docker service.  
4. Enable Docker to auto-start on server reboot.  
5. Add `ec2-user` to the `docker` group so Docker runs without `sudo`.  
6. Log out and reconnect via SSH for the group change to take effect.  
7. Verify Docker is running by checking its version.  
  
---  
  
### Task F3: Pull and Run the App on EC2  
  
Gukesh will now pull the Zomato image from Docker Hub and run it on the live cloud server.  
  
Do the following on the EC2 instance:  
  
1. Pull `your-dockerhub-username/zomato-status:v1` from Docker Hub.  
2. Run a container from that image. Name it `zomato-live`. Map port `80` to `80`. Run in detached mode.  
3. Confirm the container is running with `docker ps`.  
4. On your local machine, open a browser and visit `http://your-ec2-ip`. The Zomato Order Status page must be visible from the public internet.  
5. Note the EC2 IP you visited and confirm the page heading is visible. Write this in your answer sheet.  
  
---  
  
### Task F4: Deploy Updated Code to EC2 Using Git  
  
Dinesh made a code change locally and pushed it to GitHub. Now EC2 must run the updated version.  
  
Do the following:  
  
**On EC2:**  
  
1. Create a folder called `zomato-deploy` in the home directory.  
2. Clone your `zomato-status` GitHub repository into it.  
3. Navigate into the cloned project folder.  
4. Build a new Docker image from the cloned code. Tag it `zomato-status:v2`.  
5. Stop and remove the running `zomato-live` container.  
6. Run a new container from `zomato-status:v2`. Name it `zomato-live`. Map port `80` to `80` in detached mode.  
7. Visit `http://your-ec2-ip` in the browser and confirm the updated customer name `Suresh Sharma, Chennai` is now showing on the live server.  
  
---  
  
### Task F5: Push the v2 Image from EC2 to Docker Hub  
  
Before logging out of EC2, push the updated image so the team can use it.  
  
1. Log into Docker Hub from the EC2 terminal.  
2. Tag `zomato-status:v2` with your Docker Hub username as `your-dockerhub-username/zomato-status:v2`.  
3. Push the `v2` image to Docker Hub.  
4. Verify on Docker Hub in your browser that both `v1` and `v2` tags are present.  
5. Log out of the EC2 instance.  
  
---  
  
## Section G: Final Cleanup  
  
---  
  
### Task G1: Clean Up Your Local System  
  
Ratnesh performs a final cleanup on the local machine after all tasks are complete.  
  
Do the following on your local WSL terminal:  
  
1. List all containers — running and stopped.  
2. Stop all running containers using a single command.  
3. Remove all stopped containers using a single command.  
4. List all Docker images on your system.  
5. Remove `zomato-status:v1`, `zomato-status:v2`, and both Docker Hub tagged images.  
6. Remove both `nginx:latest` and `nginx:alpine` images.  
7. Run Docker system prune to remove all unused data. Confirm when prompted.  
8. Run `docker images` and `docker ps -a` as a final check. Both lists should be empty or near empty.  
  
---  
  
## End of Test  
  
---  
  
> Before submitting, review your answer sheet and confirm:  
> - MCQ answers are written for all 10 questions.  
> - The Zomato page was visible at `http://localhost:9090` and `http://localhost:9091`.  
> - Both Railways pages were visible at `http://localhost:8001` and `http://localhost:8002`.  
> - The `v2` Zomato page showed the updated customer name.  
> - The GitHub repository shows all files including the Dockerfile.  
> - Docker Hub shows both `v1` and `v2` image tags.  
> - The Zomato page was live and visible at the EC2 public IP.  
> - Docker system prune was run and the system is cleaned up.  
  
---  
  
*Docker Practical Test*