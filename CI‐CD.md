We choose a ubuntu server to handle our server side code .We choose docker also.
Below is process of using github action and ssh to do the work : 
To set up a Git repository on your server and deploy code from GitHub using Docker and GitHub Actions, follow these steps:

### 1. **Set Up the Git Repository on Your Server**

1. **SSH into Your Server:**
   ```bash
   ssh username@server_ip
   ```

2. **Install Git:**
   Make sure Git is installed on your server. If not, install it:
   ```bash
   sudo apt-get update
   sudo apt-get install git
   ```

3. **Create a New Git Repository:**
   Navigate to the directory where you want to create the repository:
   ```bash
   mkdir my-repo.git
   cd my-repo.git
   git init --bare
   ```

   A bare repository is a repository that doesn’t have a working directory. It’s used as a central repository where you push code to.

4. **Set Up SSH Access for Git Operations:**
   Ensure that your server has the appropriate SSH key configured to allow access. You might need to add your SSH public key to the `~/.ssh/authorized_keys` file on the server.

### 2. **Push Your Code from GitHub to Your Server**

1. **Add Your Server as a Remote Repository:**
   On your local machine or from your GitHub Actions workflow, add the server repository as a remote:
   ```bash
   git remote add server ssh://username@server_ip/path/to/my-repo.git
   ```

2. **Push Your Code to the Server Repository:**
   Push your code to the new remote repository:
   ```bash
   git push server main
   ```

### 3. **Set Up Docker on Your Server**

1. **Install Docker:**
   Follow the official Docker installation instructions for your server's operating system. For example, on Ubuntu:
   ```bash
   sudo apt-get update
   sudo apt-get install docker.io
   sudo systemctl enable docker
   sudo systemctl start docker
   ```

2. **Install Docker Compose (Optional but recommended):**
   ```bash
   sudo curl -L "https://github.com/docker/compose/releases/download/$(curl -s https://api.github.com/repos/docker/compose/releases/latest | grep tag_name | cut -d '"' -f 4)/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   ```

### 4. **Create a Dockerfile for Your Application**

1. **Add a Dockerfile to Your Project:**
   Create a `Dockerfile` in your GitHub repository root with the necessary instructions to build your application.

   Example `Dockerfile`:
   ```Dockerfile
   # Use the official image as a parent image
   FROM node:14

   # Set the working directory in the container
   WORKDIR /app

   # Copy the package.json and install dependencies
   COPY package*.json ./
   RUN npm install

   # Copy the rest of your application code
   COPY . .

   # Expose the port your application runs on
   EXPOSE 3000

   # Command to run your application
   CMD ["npm", "start"]
   ```

2. **Create a `docker-compose.yml` (if needed):**
   If you use Docker Compose, add a `docker-compose.yml` file to manage your services.

   Example `docker-compose.yml`:
   ```yaml
   version: '3'
   services:
     app:
       build: .
       ports:
         - "3000:3000"
       volumes:
         - .:/app
       restart: always
   ```

### 5. **Set Up GitHub Actions for CI/CD**

1. **Create a GitHub Actions Workflow:**
   In your GitHub repository, create a directory for workflows and add a workflow YAML file.

   Create `.github/workflows/deploy.yml`:
   ```yaml
   name: Deploy to Server

   on:
     push:
       branches:
         - main

   jobs:
     build:
       runs-on: ubuntu-latest

       steps:
         - name: Checkout code
           uses: actions/checkout@v3

         - name: Set up Docker Buildx
           uses: docker/setup-buildx-action@v2

         - name: Cache Docker layers
           uses: actions/cache@v3
           with:
             path: /tmp/.buildx-cache
             key: ${{ runner.os }}-buildx-${{ github.sha }}
             restore-keys: |
               ${{ runner.os }}-buildx-

         - name: Build and push Docker image
           uses: docker/build-push-action@v4
           with:
             context: .
             file: ./Dockerfile
             push: false
             tags: my-app:latest

         - name: Deploy to server
           env:
             SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
           run: |
             echo "$SSH_PRIVATE_KEY" > private_key
             chmod 600 private_key
             scp -i private_key -r * username@server_ip:/path/to/deploy
             ssh -i private_key username@server_ip 'docker-compose -f /path/to/deploy/docker-compose.yml up -d'
   ```

2. **Add Secrets to GitHub:**
   Go to your GitHub repository’s settings and add the following secrets:
   - `SSH_PRIVATE_KEY`: The private key corresponding to the public key you’ve added to your server for SSH access.

### 6. **Verify and Test**

1. **Push Changes:**
   Push a change to the `main` branch of your GitHub repository and monitor the Actions tab to see the deployment process.

2. **Check Deployment:**
   SSH into your server and verify that the Docker container is running as expected:
   ```bash
   docker ps
   ```

By following these steps, you should be able to deploy your application from GitHub to your server using Docker and GitHub Actions.