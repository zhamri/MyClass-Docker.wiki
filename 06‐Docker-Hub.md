## 1️⃣ Log in to Docker Hub
In your terminal:
```
docker login
```
You’ll be prompted for:
```makefile
Username: zhamri
Password: ********
```
✅ You should see:
```
Login Succeeded
```
>You also can use Docker Desktop to Login using your gmail account. Then the `Login Succeeded` will be showed in your terminal.

## 2️⃣ Tag your image with your Docker Hub username
If your local image is named `angular-get-api:latest`, tag it as:
```
docker tag angular-get-api:latest zhamri/angular-get-api:latest
```
✅ You can verify:
```
docker images
```
You should now see something like:
```
REPOSITORY                TAG       IMAGE ID       SIZE
zhamri/angular-get-api    latest    5a3b9c4d1234   75MB
angular-get-api           latest    5a3b9c4d1234   75MB
```

## 3️⃣ Push to Docker Hub
```
docker push zhamri/angular-get-api:latest
```

## 4️⃣ Confirm on Docker Hub
Visit: https://hub.docker.com/repositories/zhamri

## 5️⃣ Pull it from anywhere
To use the image on another machine or server:
```
docker pull zhamri/angular-get-api:latest
docker run -d -p 3000:80 zhamri/angular-get-api:latest
```
✅ Now you can access your app via:
```
http://localhost:3000
```









