.env file
```bash
http.server.port=1337
HTTP_SERVER_CORS=*

DATABASE_DRIVER=mysql
DATABASE_NAME=test
DATABASE_USER=test
DATABASE_PASSWORD=test
DATABASE_HOST=db
DATABASE_PORT=3306

AUTH_PROVIDER=none
```

Run Pastefy on port 8080
```bash
docker build -t pastefy:latest .
docker run -p 8080:1337 pastefy:latest
```
or
```bash
docker-compose up
```