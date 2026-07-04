## 1️⃣ Make sure your Angular app builds successfully
From your Angular project folder, run:
```bash
ng build --configuration production
```
✅ This will generate your build output in:
```bash
dist/<project-name>/
```

## 2️⃣ Create a Dockerfile in the root folder
Create a file named `Dockerfile` (no extension) next to your `package.json`:
```bash
# -------- Stage 1: Build --------
FROM node:20-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
# Build for production
RUN npm run build -- --configuration production

# -------- Stage 2: Nginx --------
FROM nginx:alpine

# (Optional) custom nginx config for SPA routing
# COPY nginx.conf /etc/nginx/conf.d/default.conf

# IMPORTANT: Angular 17+ output is in dist/<project-name>/browser
# Replace <project-name> with the name from angular.json
COPY --from=build /app/dist/MyTutorial-Angular/browser/ /usr/share/nginx/html/

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## 3️⃣ Create a .dockerignore
(Optional, but improves build speed)
```
node_modules
.git
.gitignore
Dockerfile
dist
```

## 4️⃣ Build the Docker image
In the same directory as your Dockerfile:
```
docker build -t angular-get-api:latest .
```
- ✅ This:
     - Builds your Angular app
     - Packages it into an Nginx web server

## 5️⃣ Run the container
```
docker run -d -p 3000:80 angular-get-api:latest
```
Then open:
- http://localhost:3000
>You should see your Angular app running in Docker


## Pull the Docker Image
https://hub.docker.com/r/zhamri/angular-get-api
```
docker pull zhamri/angular-get-api:latest
```