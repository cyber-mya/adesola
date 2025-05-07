FROM nginx:alpine
COPY . /usr/share/nginx/html
Now commit and push:



git add .
git commit -m "Initial static site for Jenkins"
git push origin main  # or master




STEP 2: Setup Jenkins Pipeline Job
Login to Jenkins at http://localhost:8080 or your instance IP.


Create a New Job

Go to Dashboard > New Item

Name: static-site-deploy

Type: Freestyle project

Click OK




STEP 3: Connect to GitHub Repo

Under Source Code Management:
Select: Git

Repo URL: https://github.com/adesola/adesola.git

Choose or add credentials (GitHub Personal Access Token)

Generate a token from GitHub with repo access

If you're storing the project in a subdirectory (e.g. static-site), make sure to cd into it in the build step.


STEP 4: Configure Build Trigger (Optional)

If you want Jenkins to pull changes automatically:

Under Build Triggers → Select Poll SCM

Add H/2 * * * * to check every 2 minutes (optional)

STEP 5: Add the Docker Build & Deploy Script
Scroll to Build > Add build step > Execute shell


Paste the script below:


cd static-site
# Build the Docker image
docker build -t static-site .

# Stop previous container if running
docker stop static-site || true
docker rm static-site || true

# Run new container
docker run -d -p 8085:80 --name static-site static-site




then Save the job.



STEP 6: Test the Pipeline
On Jenkins dashboard, open your new job

Click Build Now

View the Console Output for logs

After successful build, go to:



http://localhost:8085


You should see:

"Hello from Jenkins CI/CD!"

STEP 7: Make a Code Change to Test CI/CD

Go to your local project:


nano static-site/index.html

Change the text, save, then:

FROM nginx:alpine
COPY . /usr/share/nginx/html

