## Example
```
docker run --name mysql-zhamri -p 3308:3306 -e MYSQL_ROOT_PASSWORD=abc1234 -d mysql:latest

mysql -h 127.0.0.1 -P 3302 -u root -p
```