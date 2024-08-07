To hide sensitive information in your repository and set up a deployment process that runs after any commit, you can use environment variables and GitHub Actions. Here's how you can do it:

### 1. Use Environment Variables

Store sensitive information in environment variables rather than hard-coding them in your code. For local development, you can use a `.env` file. For deployment, you can use GitHub Secrets.

#### Example `.env` File

Create a `.env` file in your project root (this file should not be committed to your repository):

```
# .env
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_password
POSTGRES_DB=your_db
DATABASE_URL=postgres://your_user:your_password@postgres/your_db
TELEGRAM_TOKEN=your_telegram_token
WEBHOOK_URL=your_secret_url
```

Update your Docker Compose file to use these environment variables:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  backend:
    build:
      context: ./backend
    environment:
      DATABASE_URL: ${DATABASE_URL}
    ports:
      - "8000:8000"
    depends_on:
      - postgres

  bot:
    build:
      context: ./bot
    environment:
      TELEGRAM_TOKEN: ${TELEGRAM_TOKEN}
      WEBHOOK_URL: ${WEBHOOK_URL}
    ports:
      - "443:443"
    depends_on:
      - backend

  frontend:
    build:
      context: ./frontend
    ports:
      - "443:443"

volumes:
  postgres_data:
```

### 2. GitHub Secrets

Store your sensitive information as GitHub Secrets. Go to your repository on GitHub, navigate to **Settings > Secrets and variables > Actions > New repository secret**, and add your secrets.

### 3. GitHub Actions Workflow

Create a GitHub Actions workflow to deploy your code after any commit. Here is an example `.github/workflows/deploy.yml` file:

```yaml
name: Deploy to Server

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Login to Docker Hub
        uses: docker/login-action@v1
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push Docker images
        run: |
          docker-compose -f docker-compose.yml build
          docker-compose -f docker-compose.yml push

      - name: Deploy to Server
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          SERVER: ${{ secrets.SERVER }}
          USERNAME: ${{ secrets.USERNAME }}
        run: |
          echo "$SSH_PRIVATE_KEY" > private_key
          chmod 600 private_key
          scp -i private_key docker-compose.yml $USERNAME@$SERVER:/path/to/deploy/
          ssh -i private_key $USERNAME@$SERVER 'cd /path/to/deploy && docker-compose down && docker-compose up -d'

      - name: Cleanup
        run: rm private_key
```

### Explanation

1. **Checkout code**: Checks out your repository code.
2. **Set up Docker Buildx**: Sets up Docker Buildx for multi-platform builds.
3. **Login to Docker Hub**: Logs in to Docker Hub using GitHub Secrets.
4. **Build and push Docker images**: Builds and pushes your Docker images.
5. **Deploy to Server**: Uses SSH to copy the `docker-compose.yml` file to your server and deploy the services using Docker Compose.
6. **Cleanup**: Removes the private key file from the runner.

### GitHub Secrets

- `DOCKER_USERNAME`: Your Docker Hub username.
- `DOCKER_PASSWORD`: Your Docker Hub password.
- `SSH_PRIVATE_KEY`: Your SSH private key for connecting to your server.
- `SERVER`: Your server address (e.g., `your.server.com`).
- `USERNAME`: Your SSH username for connecting to your server.

### 4. `.gitignore`

Ensure your `.env` file and other sensitive files are not committed to your repository by adding them to `.gitignore`:

```
# .gitignore
.env
private_key
```

### Final Steps

1. **Commit your changes**: Commit your changes to your repository. GitHub Actions will trigger the workflow on a push to the main branch.
2. **Monitor GitHub Actions**: Check the Actions tab on your GitHub repository to monitor the deployment process.

By following these steps, you can securely manage sensitive information and automate deployment to your server.