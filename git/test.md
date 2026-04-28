# Git and GitHub - Practical Test  
### Version Control and Collaboration for Developers  
  
---  
  
> **Instructions to Students**  
>  
> - This is a hands-on practical test. All tasks must be performed on your terminal (WSL on Windows).  
> - Read each scenario carefully before typing any command.  
> - Write your commands in the answer sheet provided separately.  
> - You may use `git --help` or `git <command> --help` if you are stuck on syntax. Do not use Google or any external resource.  
> - Wherever a GitHub username or repository URL is needed, use your own GitHub account.  
> - Work independently. All the best!  
  
---  
  
## Section A: Setting Up Git for the First Time  
  
---  
  
### Task A1: Configure Your Identity  
  
You are Ramesh, a fresher who has just joined the IT team at Indian Railways, Pune. Before you can start using Git, you need to configure your identity on the system. Git uses this information to tag every commit you make.  
  
Do the following:  
  
1. Set your global username in Git to your own name.  
2. Set your global email address in Git to your own email.  
3. Confirm that both settings have been saved correctly by displaying all global Git configuration values.  
4. Display only the configured username to verify it.  
5. Display only the configured email to verify it.  
  
---  
  
### Task A2: Create and Initialize a Local Repository  
  
Ramesh has been asked to start a new project called `lic-portal` for LIC (Life Insurance Corporation). He needs to create the project folder and initialize it as a Git repository.  
  
Do the following:  
  
1. Create a new folder called `lic-portal` in your home directory.  
2. Navigate into `lic-portal`.  
3. Initialize this folder as a Git repository.  
4. Confirm the repository was initialized by listing all files including hidden ones. You should see a `.git` folder.  
5. Check the current status of the repository.  
  
---  
  
## Section B: Staging Area and First Commit  
  
---  
  
### Task B1: Understanding the Staging Area  
  
Suresh is explaining to the fresher Mahesh how Git tracks files. Before any file appears in a commit, it must pass through the staging area. Mahesh now needs to practice this himself.  
  
Do the following inside the `lic-portal` folder:  
  
1. Create a file called `README.md` and write the following line into it:  
   ```  
   # LIC Portal - Insurance Management System  
   ```  
2. Create a file called `index.html` with the following content:  
   ```  
   <html>  
   <body>  
   <h1>Welcome to LIC Portal</h1>  
   </body>  
   </html>  
   ```  
3. Check the status of the repository. Note that both files appear as untracked.  
4. Add only `README.md` to the staging area.  
5. Check the status again. Notice that `README.md` is staged but `index.html` is still untracked.  
6. Now add `index.html` to the staging area as well.  
7. Check the status one more time to confirm both files are staged and ready to commit.  
  
---  
  
### Task B2: Making Your First Commit  
  
The files are staged. Now Mahesh needs to make his first commit with a proper message.  
  
Do the following:  
  
1. Commit the staged files with the message: `Initial commit: added README and index page`  
2. Check the status after committing. It should show nothing to commit.  
3. View the commit history to confirm the commit was recorded with the correct message, author name, and email.  
  
---  
  
### Task B3: Making More Changes and Committing  
  
Dinesh, the senior developer, has asked Mahesh to add a stylesheet and a JavaScript file to the project.  
  
Do the following:  
  
1. Create a file called `style.css` with the following content:  
   ```  
   body { font-family: Arial; background: #f0f0f0; }  
   ```  
2. Create a file called `app.js` with the following content:  
   ```  
   console.log("LIC Portal loaded successfully");  
   ```  
3. Add both files to the staging area in a single command.  
4. Commit with the message: `Added stylesheet and JavaScript file`  
5. Now open `README.md` and add a second line to it using `echo`:  
   ```  
   Developed for LIC India by the Pune IT Team  
   ```  
6. Add `README.md` to staging.  
7. Commit with the message: `Updated README with project description`  
8. View the full commit log and confirm all three commits are visible.  
  
---  
  
## Section C: Viewing History and Changes  
  
---  
  
### Task C1: Reading the Commit Log  
  
Nitesh is a team lead reviewing the work done by the freshers. He uses Git log to understand the history of the project.  
  
Inside `lic-portal`, do the following:  
  
1. View the full commit history with all details.  
2. View the commit history in a compact one-line format.  
3. View only the last 2 commits.  
4. View the commit history along with the actual file changes introduced in each commit.  
  
---  
  
### Task C2: Checking What Changed  
  
Kamlesh made some changes to a file and wants to check what exactly has changed before staging it.  
  
Do the following:  
  
1. Open `style.css` and add a new line using `echo`:  
   ```  
   h1 { color: #003399; }  
   ```  
2. Before staging, check what has changed in the working directory compared to the last commit.  
3. Now stage `style.css`.  
4. Check what has changed between the staging area and the last commit.  
5. Commit with the message: `Updated CSS with heading color for LIC branding`  
  
---  
  
## Section D: Branching and Checkout  
  
---  
  
### Task D1: Creating and Switching Branches  
  
Mukesh is a developer at Flipkart. The team follows a rule: never develop directly on the `main` branch. Every new feature must be built on a separate branch.  
  
Inside the `lic-portal` project, do the following:  
  
1. Check which branch you are currently on.  
2. Create a new branch called `feature-login-page`.  
3. Switch to the `feature-login-page` branch.  
4. Confirm you are now on the new branch.  
5. Create a file called `login.html` with the following content:  
   ```  
   <html>  
   <body>  
   <h1>LIC Login Page</h1>  
   <form>  
   <input type="text" placeholder="Policy Number">  
   <input type="password" placeholder="Password">  
   <button>Login</button>  
   </form>  
   </body>  
   </html>  
   ```  
6. Stage and commit this file with the message: `Added login page for LIC portal`  
7. View the log on this branch. The login page commit should be visible.  
  
---  
  
### Task D2: Working Across Multiple Branches  
  
Himesh is working on two features simultaneously. He needs to switch between branches without losing his work.  
  
Do the following:  
  
1. Switch back to the `main` branch.  
2. Confirm that `login.html` is NOT visible here. It only exists on `feature-login-page`.  
3. Create a second new branch called `feature-dashboard`.  
4. Switch to `feature-dashboard`.  
5. Create a file called `dashboard.html` with the following content:  
   ```  
   <html>  
   <body>  
   <h1>LIC Dashboard</h1>  
   <p>Welcome, Policy Holder</p>  
   </body>  
   </html>  
   ```  
6. Stage and commit with the message: `Added dashboard page`  
7. List all branches. You should see `main`, `feature-login-page`, and `feature-dashboard`.  
8. Switch back to `main`.  
  
---  
  
### Task D3: Creating a Branch and Switching in One Command  
  
Gukesh learned a shortcut for creating and switching to a branch in a single command.  
  
Do the following:  
  
1. From `main`, create and switch to a new branch called `feature-footer` in a single command.  
2. Confirm you are on `feature-footer`.  
3. Create a file called `footer.html` with one line:  
   ```  
   <footer>LIC of India - Est. 1956</footer>  
   ```  
4. Stage and commit with the message: `Added footer component`  
5. Switch back to `main`.  
  
---  
  
## Section E: Merging Branches  
  
---  
  
### Task E1: Merging a Feature Branch into Main  
  
Jitesh has completed the login page feature. The team lead Suresh has reviewed it and approved the code. Now it must be merged into `main`.  
  
Do the following:  
  
1. Make sure you are on the `main` branch.  
2. Merge the `feature-login-page` branch into `main`.  
3. View the commit log on `main`. The login page commit should now be part of `main`.  
4. Confirm `login.html` now exists in the `main` branch.  
5. After merging, delete the `feature-login-page` branch as it is no longer needed.  
6. List all branches to confirm it has been deleted.  
  
---  
  
### Task E2: Merging Remaining Feature Branches  
  
Ratnesh is the project lead. He wants all completed features merged into `main` before release.  
  
Do the following:  
  
1. Merge `feature-dashboard` into `main`. Write an appropriate merge commit message.  
2. Merge `feature-footer` into `main`.  
3. View the final commit log on `main`. All features should be visible.  
4. List all files in the project folder. You should now see all files from all merged branches.  
5. Delete both `feature-dashboard` and `feature-footer` branches.  
6. List all branches to confirm only `main` remains.  
  
---  
  
## Section F: Working with GitHub (Remote Repository)  
  
---  
  
### Task F1: Pushing Your Local Repository to GitHub  
  
Nitesh has been told that all code must be stored on GitHub so the team can collaborate. He needs to push the `lic-portal` project to a new GitHub repository.  
  
Do the following:  
  
1. Log into your GitHub account in the browser and create a new public repository named `lic-portal`. Do not initialize it with a README (since you already have one locally).  
2. Add the GitHub repository as a remote named `origin` using the HTTPS URL of your repository.  
3. Confirm the remote has been added by listing all remotes with their URLs.  
4. Push the `main` branch to GitHub.  
5. Refresh your GitHub repository page in the browser and confirm all files are visible.  
  
---  
  
### Task F2: Making Changes and Pushing Updates  
  
Mukesh made a change to the project and now needs to push the update to GitHub so the whole team can see it.  
  
Do the following:  
  
1. Create a new file called `contact.html` in the `lic-portal` project with the following content:  
   ```  
   <html>  
   <body>  
   <h1>Contact LIC Helpdesk</h1>  
   <p>Toll Free: 1800-33-5232</p>  
   <p>Email: support@licindia.in</p>  
   </body>  
   </html>  
   ```  
2. Stage the file.  
3. Commit with the message: `Added contact page with LIC helpdesk details`  
4. Push the new commit to GitHub.  
5. Verify on GitHub that `contact.html` is now visible in the repository.  
  
---  
  
### Task F3: Cloning a Repository  
  
Himesh has just joined the Flipkart development team in Chennai. The project already exists on GitHub and he needs to get a copy on his local machine.  
  
Do the following:  
  
1. Navigate to your home directory.  
2. Clone your `lic-portal` GitHub repository into a new folder called `lic-portal-clone`.  
3. Navigate into `lic-portal-clone`.  
4. List all files to confirm the full project was downloaded.  
5. Check the commit history to confirm all previous commits are present in the clone.  
6. Check the configured remote of the cloned repository.  
  
---  
  
## Section G: Collaboration Workflow  
  
---  
  
### Task G1: Simulating a Team Collaboration  
  
Ramesh and Suresh are two developers working on the same GitHub project. This task simulates how two developers collaborate using different clones of the same repository.  
  
You will use two folders to simulate this: `lic-portal` (Developer 1 - Ramesh) and `lic-portal-clone` (Developer 2 - Suresh).  
  
Do the following:  
  
**As Developer 2 (Suresh) - working in `lic-portal-clone`:**  
  
1. Navigate into `lic-portal-clone`.  
2. Create a new branch called `feature-about-page`.  
3. Switch to that branch.  
4. Create a file called `about.html` with the following content:  
   ```  
   <html>  
   <body>  
   <h1>About LIC of India</h1>  
   <p>Established in 1956. Trusted by millions of Indians.</p>  
   </body>  
   </html>  
   ```  
5. Stage and commit with the message: `Added about page for LIC portal`  
6. Push this branch to GitHub.  
  
**As Developer 1 (Ramesh) - working in `lic-portal`:**  
  
7. Navigate into `lic-portal`.  
8. Fetch the latest changes from GitHub without merging.  
9. Check what branches are now available on the remote.  
10. Pull the `feature-about-page` branch changes.  
11. Switch to `main` and merge `feature-about-page` into `main`.  
12. Push the updated `main` to GitHub.  
  
---  
  
### Task G2: Pulling Updates from Remote  
  
Jitesh is working on a project where another team member has pushed new changes to GitHub. Jitesh needs to bring those changes into his local copy.  
  
Do the following (working in `lic-portal-clone`):  
  
1. Switch to `main`.  
2. Pull the latest changes from GitHub so that Suresh's local `main` is now in sync with what Ramesh pushed.  
3. View the commit log to confirm the merge of `feature-about-page` is now visible locally.  
4. List all files to confirm `about.html` is now present.  
  
---  
  
## Section H: SSH Key Setup for GitHub (New Concept)  
  
---  
  
> **Note to Students**  
>  
> This section introduces SSH (Secure Shell) as a method of authenticating with GitHub without typing your password every time. You have used HTTPS so far. SSH uses a pair of keys: a private key that stays on your machine and a public key that you add to GitHub. When you connect, GitHub verifies your identity using these keys. Read each step carefully.  
  
---  
  
### Task H1: Generate an SSH Key Pair  
  
Gukesh is tired of typing his GitHub password every time he pushes code. His senior tells him to set up an SSH key for passwordless authentication.  
  
Do the following:  
  
1. Check if an SSH key already exists on your system by listing the contents of the `.ssh` folder in your home directory. If the folder does not exist, that is fine.  
2. Generate a new SSH key pair using the `ed25519` algorithm. Use your GitHub email address as the label. When prompted for a file location, press Enter to accept the default. When prompted for a passphrase, press Enter twice to skip.  
3. Confirm the key was created by listing the contents of the `.ssh` folder. You should see two files: `id_ed25519` (private key) and `id_ed25519.pub` (public key).  
4. Display the contents of the public key file. Copy the entire output.  
  
---  
  
### Task H2: Add the SSH Key to GitHub  
  
1. In your browser, go to GitHub and open Settings.  
2. Navigate to SSH and GPG Keys and click New SSH Key.  
3. Give it a title such as `WSL-Laptop` and paste the public key you copied in Task H1.  
4. Save it.  
5. Back in your terminal, test the SSH connection to GitHub using the following command:  
   ```  
   ssh -T git@github.com  
   ```  
6. If the connection is successful, GitHub will respond with a message that includes your username. Write down what you see in your answer sheet.  
  
---  
  
### Task H3: Switch Your Repository from HTTPS to SSH  
  
Now that the SSH key is set up, Gukesh wants to switch his `lic-portal` repository to use SSH instead of HTTPS so he no longer needs to enter his password.  
  
Do the following:  
  
1. Navigate into the `lic-portal` folder.  
2. Display the current remote URL. It should be an HTTPS URL.  
3. Change the remote URL from HTTPS to the SSH URL of your GitHub repository. The SSH URL format is: `git@github.com:your-username/lic-portal.git`  
4. Display the remote URL again to confirm it has changed to the SSH format.  
5. Make a small change to any file. For example, add one line to `README.md`:  
   ```  
   SSH authentication is now configured.  
   ```  
6. Stage, commit with the message `Switched to SSH authentication`, and push.  
7. Confirm the push was successful without being asked for a password.  
  
---  
  
## Section I: Git Status and Log - Final Review  
  
---  
  
### Task I1: Full Status Check and Clean Working Tree  
  
Ratnesh is preparing for a code review. Before submitting, he must ensure there are no uncommitted changes and the working tree is clean.  
  
Do the following inside `lic-portal`:  
  
1. Check the current status of the repository. It should show nothing to commit.  
2. Create a temporary file called `temp-notes.txt` and write anything into it.  
3. Check the status again. It should now show `temp-notes.txt` as untracked.  
4. Delete the file.  
5. Check the status one final time to confirm the working tree is clean again.  
  
---  
  
### Task I2: Reading and Understanding the Full Log  
  
Dinesh is doing a final audit of the `lic-portal` project before handing it over to the client.  
  
Do the following:  
  
1. View the complete commit history of the project in one-line format.  
2. View the commit history with a graph showing branches and merges.  
3. Find the commit hash of the very first commit made to this project.  
4. View the full details of only that first commit using its commit hash.  
5. Count how many total commits exist in the repository.  
  
---  
  
## End of Test  
  
---  
  
> Before submitting, review your answer sheet and confirm:  
> - Git config shows your correct name and email.  
> - All commits have clear, descriptive messages.  
> - All branches were created, used, merged, and deleted as instructed.  
> - The GitHub repository is visible in the browser with all files.  
> - SSH key is added to GitHub and the connection test was successful.  
> - The final `git status` shows a clean working tree.  
  
---  
  
*Git and GitHub Practical Test | Prepared for Beginner and Fresher Level Students*