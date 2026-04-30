# Practical Assessment  
### Git + Linux + Docker + AWS EC2  
  
---  
  
> **Instructions to Students**  
>  
> - This assessment has 3 independent problems. You can solve them in any order.  
> - Each problem is a complete real-world task from start to finish.  
> - All tasks must be performed on your terminal (WSL on Windows) and on your AWS EC2 instance.  
> - Read the full problem before starting. Understand what is being asked before typing the first command.  
> - All web application code is provided. Type it exactly as shown.  
> - Use your own Docker Hub account and GitHub account wherever needed.  
> - Your trainer will provide the EC2 key file and the EC2 public IP for each problem that requires it.  
> - Do not use Google. You may use `--help` flags.  
> - Work independently.  
  
---  
  
---  
  
## Problem 1: Indian Railways Status Board — Full Pipeline with EC2 Security Group Verification  
  
---  
  
### Background  
  
You are Dinesh, a DevOps engineer at the Indian Railways IT Centre, Pune. The team has built a live train status board web page. Your complete task is to build it as a Docker image, push it to Docker Hub, spin up a fresh AWS EC2 Ubuntu instance using a template from the AWS console, verify the security group allows HTTP traffic, clone the project from GitHub on EC2, pull and run the Docker image, and finally verify the deployment publicly. You will also rotate the deployment by pushing a v2 image with an updated board.  
  
Your trainer will provide: EC2 public IP and key file `railways-key.pem`.  
  
---  
  
### Your Task  
  
---  
  
#### Step 1: Create the Project  
  
1. Create a folder called `railways-board` in your home directory and navigate into it.  
2. Create the following three files with the exact content shown.  
  
---  
  
**index.html**  
  
```html  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>Indian Railways - Live Status Board</title>  
  <link rel="stylesheet" href="style.css">  
</head>  
<body>  
  <header>  
    <div class="logo">  
      <span class="ir">Indian Railways</span>  
      <span class="badge">LIVE STATUS BOARD</span>  
    </div>  
    <p class="station">Pune Junction — Platform View</p>  
  </header>  
  <main>  
    <table>  
      <thead>  
        <tr>  
          <th>Train No.</th>  
          <th>Train Name</th>  
          <th>From</th>  
          <th>Scheduled</th>  
          <th>Status</th>  
        </tr>  
      </thead>  
      <tbody>  
        <tr>  
          <td>12127</td>  
          <td>Intercity Express</td>  
          <td>Mumbai CST</td>  
          <td>07:45</td>  
          <td class="on-time">ON TIME</td>  
        </tr>  
        <tr>  
          <td>11301</td>  
          <td>Udyan Express</td>  
          <td>Bengaluru</td>  
          <td>09:10</td>  
          <td class="delayed">DELAYED 25 min</td>  
        </tr>  
        <tr>  
          <td>12025</td>  
          <td>Shatabdi Express</td>  
          <td>Mumbai CST</td>  
          <td>10:00</td>  
          <td class="on-time">ON TIME</td>  
        </tr>  
        <tr>  
          <td>17031</td>  
          <td>Mumbai Express</td>  
          <td>Hyderabad</td>  
          <td>11:30</td>  
          <td class="delayed">DELAYED 10 min</td>  
        </tr>  
        <tr>  
          <td>12163</td>  
          <td>Dadar Express</td>  
          <td>Chennai</td>  
          <td>13:15</td>  
          <td class="on-time">ON TIME</td>  
        </tr>  
      </tbody>  
    </table>  
    <button onclick="refresh()">Refresh Board</button>  
    <p id="last-updated"></p>  
  </main>  
  <script src="app.js"></script>  
</body>  
</html>  
```  
  
---  
  
**style.css**  
  
```css  
* { box-sizing: border-box; margin: 0; padding: 0; }  
body { font-family: Arial, sans-serif; background: #0d1b2a; color: #e0e0e0; min-height: 100vh; }  
header {  
  background: #112240;  
  padding: 18px 28px;  
  border-bottom: 3px solid #f0a500;  
}  
.logo { display: flex; align-items: center; gap: 16px; }  
.ir { font-size: 1.6rem; font-weight: bold; color: #f0a500; }  
.badge {  
  background: #f0a500;  
  color: #0d1b2a;  
  font-size: 0.7rem;  
  font-weight: bold;  
  padding: 4px 10px;  
  border-radius: 4px;  
  letter-spacing: 1px;  
}  
.station { font-size: 0.85rem; color: #90a4ae; margin-top: 6px; }  
main { padding: 30px 20px; max-width: 900px; margin: 0 auto; }  
table { width: 100%; border-collapse: collapse; margin-bottom: 24px; }  
thead { background: #112240; }  
th { padding: 12px 16px; text-align: left; font-size: 0.85rem; color: #90a4ae; text-transform: uppercase; letter-spacing: 0.5px; }  
td { padding: 14px 16px; border-bottom: 1px solid #1e3a5f; font-size: 0.95rem; }  
tr:hover { background: #112240; }  
.on-time { color: #66bb6a; font-weight: bold; }  
.delayed { color: #ef5350; font-weight: bold; }  
button {  
  background: #f0a500;  
  color: #0d1b2a;  
  border: none;  
  padding: 10px 28px;  
  border-radius: 5px;  
  font-size: 0.95rem;  
  font-weight: bold;  
  cursor: pointer;  
}  
#last-updated { margin-top: 14px; font-size: 0.82rem; color: #78909c; }  
```  
  
---  
  
**app.js**  
  
```javascript  
function refresh() {  
  const now = new Date();  
  document.getElementById("last-updated").textContent =  
    "Last refreshed at: " + now.toLocaleTimeString("en-IN");  
}  
```  
  
---  
  
3. Confirm all three files exist in `railways-board` by listing the folder.  
  
---  
  
#### Step 2: Write the Dockerfile and Build the Image  
  
1. Create a `Dockerfile` inside `railways-board`:  
  
```dockerfile  
...  
  
```  
  
2. Build the image. Tag it `railways-board:v1`.  
3. Run a container named `railways-local` from the image. Map host port `7070` to container port `80`. Run in detached mode.  
4. Visit `http://localhost:7070` in the browser. The dark-themed status board with the gold header and five trains in the table must be visible. Click Refresh Board and confirm the timestamp updates.  
5. Stop and remove `railways-local`.  
  
---  
  
#### Step 3: Version with Git and Push to GitHub  
  
1. Initialize a Git repository inside `railways-board`.  
2. Create a `.gitignore` file containing `*.log`.  
3. Stage all files and commit with the message: `Indian Railways live status board v1`  
4. Create a new public GitHub repository named `railways-board`. Do not initialize it.  
5. Add it as remote origin and push the `main` branch.  
6. On GitHub, confirm all files including `Dockerfile` are present.  
  
---  
  
#### Step 4: Push Image to Docker Hub  
  
1. Log into Docker Hub from your terminal.  
2. Tag the image as `your-dockerhub-username/railways-board:v1`.  
3. Push it to Docker Hub.  
4. Verify the image and `v1` tag are visible on Docker Hub in the browser.  
  
---  
  
#### Step 5: Launch EC2 from a Template and Verify Security Group  
  
1. In the AWS console, launch a new EC2 instance using the existing launch template provided by your trainer. The instance will run Ubuntu.  
2. Once the instance is running, go to its Security Group in the AWS console.  
3. Verify that the following inbound rules exist. If any are missing, add them:  
   - Port 22 (SSH) — from your IP or anywhere.  
   - Port 80 (HTTP) — from anywhere (`0.0.0.0/0`).  
4. Note the public IP of the newly launched instance in your answer sheet.  
  
---  
  
#### Step 6: Connect, Install Docker, and Deploy from Docker Hub  
  
1. Set correct permissions on `railways-key.pem`.  
2. SSH into the EC2 Ubuntu instance using `ubuntu` as the username.  
3. Update all packages.  
4. Install Docker.  
5. Start and enable Docker.  
6. Add `ubuntu` to the `docker` group. Log out and reconnect.  
7. Pull `your-dockerhub-username/railways-board:v1` directly from Docker Hub on EC2.  
8. Run a container named `railways-live`. Map port `80` to `80`. Run in detached mode.  
9. Confirm the container is running with `docker ps`.  
10. On your local machine, visit `http://your-ec2-ip` in the browser. The Indian Railways status board must be publicly visible.  
  
---  
  
#### Step 7: Push a v2 Update and Redeploy on EC2 Using Git  
  
Your team lead Suresh has asked for one change: add a sixth train to the status board table.  
  
**On your local WSL terminal:**  
  
1. Open `index.html` and add the following row inside `<tbody>`, after the last `</tr>` of the Dadar Express row and before `</tbody>`:  
  
```html  
        <tr>  
          <td>16533</td>  
          <td>Kochuveli Express</td>  
          <td>Nagpur</td>  
          <td>15:50</td>  
          <td class="on-time">ON TIME</td>  
        </tr>  
```  
  
2. Stage and commit with message: `Added Kochuveli Express to status board`  
3. Push to GitHub.  
4. Build a new image from the updated code. Tag it `railways-board:v2`.  
5. Tag `v2` with your Docker Hub username and push it to Docker Hub.  
  
**On EC2:**  
  
6. Clone your `railways-board` GitHub repository into a folder called `railways-deploy` on the EC2 instance.  
7. Navigate into the cloned folder.  
8. Build `railways-board:v2` from the cloned code.  
9. Stop and remove the existing `railways-live` container.  
10. Run a new container from `railways-board:v2`. Name it `railways-live`. Map port `80` to `80`. Run in detached mode.  
11. Visit `http://your-ec2-ip` in the browser. The status board must now show six trains including Kochuveli Express in the table.  
  
---  
  
#### Step 8: Log and Verify Final State  
  
1. On EC2, list all running containers and confirm `railways-live` is running from the `v2` image.  
2. View the last 10 log lines from the `railways-live` container.  
3. On your local terminal, list all local Docker images and confirm both `railways-board:v1` and `railways-board:v2` are present.  
4. Verify on Docker Hub that both `v1` and `v2` tags are visible for `railways-board`.  
5. Log out of the EC2 instance.  
  
---  
  
#### Verification Checklist for Problem 1  
  
- `http://localhost:7070` showed the dark status board with 5 trains locally.  
- GitHub has the full project with all files and at least 2 commits.  
- Docker Hub shows both `v1` and `v2` tags.  
- EC2 security group has ports 22 and 80 open.  
- `http://your-ec2-ip` showed the v1 board initially and v2 board (with 6 trains) after the update.  
- `docker ps` on EC2 shows `railways-live` running.  
  
---  
  
---  
  
## Problem 2: LIC Policy Portal — Multi-Container App with Docker Compose and EC2 Deployment  
  
---  
  
### Background  
  
You are Suresh, a DevOps engineer at LIC (Life Insurance Corporation) IT division, Chennai. The team has built two separate web pages for the policyholder portal — a policy checker and a premium calculator. Each page will run in its own container. Docker Compose will manage both locally. After local testing, the entire application will be deployed to an AWS EC2 instance running Ubuntu.  
  
Your trainer will provide: the EC2 public IP address and the key file `lic-key.pem`.  
  
---  
  
### Your Task  
  
---  
  
#### Step 1: Build the Two Application Pages  
  
1. Create a folder called `lic-portal` in your home directory.  
2. Inside it, create two subfolders: `policy-app` and `premium-app`.  
  
---  
  
Inside `policy-app`, create the following files:  
  
**index.html**  
  
```html  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>LIC - Policy Checker</title>  
  <link rel="stylesheet" href="style.css">  
</head>  
<body>  
  <header>  
    <h1>LIC of India</h1>  
    <p>Policy Status Checker</p>  
  </header>  
  <main>  
    <div class="card">  
      <h2>Check Your Policy Status</h2>  
      <label>Policy Number</label>  
      <input type="text" id="policy" placeholder="e.g. 123456789">  
      <label>Date of Birth</label>  
      <input type="date" id="dob">  
      <button onclick="check()">Check Status</button>  
      <div id="result"></div>  
    </div>  
  </main>  
  <script>  
    function check() {  
      const p = document.getElementById("policy").value;  
      const statuses = ["Active - Premiums up to date", "Lapsed - Contact branch", "Matured - Claim pending"];  
      if (p) {  
        document.getElementById("result").innerHTML =  
          "<p class='ok'>Policy " + p + ": " + statuses[Math.floor(Math.random()*3)] + "</p>";  
      } else {  
        document.getElementById("result").innerHTML = "<p class='err'>Please enter a policy number.</p>";  
      }  
    }  
  </script>  
</body>  
</html>  
```  
  
**style.css**  
  
```css  
* { box-sizing: border-box; margin: 0; padding: 0; }  
body { font-family: Arial, sans-serif; background: #f5f7fa; }  
header { background: #1a3c6e; color: white; padding: 20px; text-align: center; }  
header h1 { font-size: 2rem; }  
main { display: flex; justify-content: center; padding: 40px 20px; }  
.card { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 4px 14px rgba(0,0,0,0.09); width: 420px; }  
.card h2 { color: #1a3c6e; margin-bottom: 20px; }  
label { display: block; font-size: 0.85rem; color: #555; margin: 12px 0 5px; }  
input { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 1rem; }  
button { background: #1a3c6e; color: white; border: none; padding: 12px; border-radius: 6px; font-size: 1rem; cursor: pointer; width: 100%; margin-top: 18px; }  
.ok { margin-top: 16px; padding: 12px; background: #e8f4e8; border-left: 4px solid #2e7d32; color: #1b5e20; border-radius: 4px; }  
.err { margin-top: 16px; padding: 12px; background: #fdecea; border-left: 4px solid #c62828; color: #b71c1c; border-radius: 4px; }  
```  
  
**Dockerfile**  
  
```dockerfile  
...  
```  
  
---  
  
Inside `premium-app`, create the following files:  
  
**index.html**  
  
```html  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>LIC - Premium Calculator</title>  
  <link rel="stylesheet" href="style.css">  
</head>  
<body>  
  <header>  
    <h1>LIC of India</h1>  
    <p>Premium Calculator</p>  
  </header>  
  <main>  
    <div class="card">  
      <h2>Calculate Your Premium</h2>  
      <label>Sum Assured (Rs.)</label>  
      <input type="number" id="sum" placeholder="e.g. 500000">  
      <label>Age</label>  
      <input type="number" id="age" placeholder="e.g. 30">  
      <label>Policy Term (Years)</label>  
      <input type="number" id="term" placeholder="e.g. 20">  
      <button onclick="calculate()">Calculate</button>  
      <div id="result"></div>  
    </div>  
  </main>  
  <script>  
    function calculate() {  
      const sum = parseFloat(document.getElementById("sum").value);  
      const age = parseInt(document.getElementById("age").value);  
      const term = parseInt(document.getElementById("term").value);  
      if (sum && age && term) {  
        const rate = 0.055 + (age * 0.001);  
        const annual = (sum * rate) / term;  
        document.getElementById("result").innerHTML =  
          "<p class='ok'>Estimated Annual Premium: <strong>Rs. " + annual.toFixed(0) + "</strong></p>";  
      } else {  
        document.getElementById("result").innerHTML =  
          "<p class='err'>Please fill all fields.</p>";  
      }  
    }  
  </script>  
</body>  
</html>  
```  
  
**style.css**  
  
```css  
* { box-sizing: border-box; margin: 0; padding: 0; }  
body { font-family: Arial, sans-serif; background: #fffde7; }  
header { background: #e65100; color: white; padding: 20px; text-align: center; }  
header h1 { font-size: 2rem; }  
main { display: flex; justify-content: center; padding: 40px 20px; }  
.card { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 4px 14px rgba(0,0,0,0.09); width: 420px; }  
.card h2 { color: #e65100; margin-bottom: 20px; }  
label { display: block; font-size: 0.85rem; color: #555; margin: 12px 0 5px; }  
input { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 1rem; }  
button { background: #e65100; color: white; border: none; padding: 12px; border-radius: 6px; font-size: 1rem; cursor: pointer; width: 100%; margin-top: 18px; }  
.ok { margin-top: 16px; padding: 12px; background: #fff8e1; border-left: 4px solid #f9a825; color: #333; border-radius: 4px; }  
.err { margin-top: 16px; padding: 12px; background: #fdecea; border-left: 4px solid #c62828; color: #b71c1c; border-radius: 4px; }  
```  
  
**Dockerfile**  
  
```dockerfile  
...  
  
```  
  
---  
  
#### Step 2: Write the Docker Compose File  
  
Create `docker-compose.yml` directly inside `lic-portal` with the following content:  
  
```yaml  
...  
  
```  
  
---  
  
#### Step 3: Run and Test Locally with Docker Compose  
  
1. From inside `lic-portal`, build and start all services in detached mode.  
2. List the running services using Docker Compose.  
3. Visit `http://localhost:8081`. The Policy Checker page with the dark blue header must be visible. Enter any policy number and click Check Status. Confirm a result appears.  
4. Visit `http://localhost:8082`. The Premium Calculator page with the orange header must be visible. Enter a sum assured, age, and term. Click Calculate. Confirm the premium appears.  
5. View the logs of only the `policy-app` service.  
6. Stop all services without removing containers.  
7. Start all services again and confirm both pages still work.  
  
---  
  
#### Step 4: Push the Project to GitHub  
  
1. Initialize a Git repository inside `lic-portal`.  
2. Create a `.gitignore` file containing `*.log`.  
3. Stage all files and commit with the message: `LIC portal with policy and premium apps using Docker Compose`  
4. Create a new public GitHub repository named `lic-portal`. Do not initialize it.  
5. Add it as remote origin and push the `main` branch.  
6. Verify on GitHub that both app folders, their files, their Dockerfiles, and `docker-compose.yml` are visible.  
  
---  
  
#### Step 5: Set Up and Connect to EC2 (Ubuntu)  
  
1. Set correct permissions on `lic-key.pem`.  
2. Connect to the EC2 Ubuntu instance via SSH. The default username for Ubuntu EC2 is `ubuntu`.  
3. Once connected, confirm the hostname and current user.  
4. Check the Ubuntu version running on the instance.  
  
---  
  
#### Step 6: Install Docker and Docker Compose on EC2  
  
1. Update all packages.  
2. Install Docker using the official Ubuntu package manager.  
3. Start and enable the Docker service.  
4. Add `ubuntu` to the `docker` group.  
5. Log out and reconnect via SSH.  
6. Verify Docker is installed by checking its version.  
7. Install Docker Compose plugin.  
8. Verify Docker Compose is working.  
  
---  
  
#### Step 7: Clone the Project and Deploy with Docker Compose on EC2  
  
1. Clone your `lic-portal` GitHub repository on the EC2 instance.  
2. Navigate into the cloned `lic-portal` folder.  
3. Build and start all services using Docker Compose in detached mode.  
4. Confirm both containers are running with `docker ps`.  
5. On your local machine, open a browser and visit `http://your-ec2-ip:8081`. The Policy Checker page must be visible from the public internet.  
6. Visit `http://your-ec2-ip:8082`. The Premium Calculator page must be visible.  
7. Note both URLs and confirm both pages work. Write this in your answer sheet.  
  
---  
  
#### Verification Checklist for Problem 2  
  
- `http://localhost:8081` and `http://localhost:8082` both worked locally.  
- `docker-compose ps` showed both services running.  
- GitHub repository contains both app folders, Dockerfiles, and `docker-compose.yml`.  
- `http://your-ec2-ip:8081` and `http://your-ec2-ip:8082` both work from the browser over the internet.  
  
---  
  
## End of Assessment*Practical Assessment | Git + Linux + Docker + AWS EC2 *  
