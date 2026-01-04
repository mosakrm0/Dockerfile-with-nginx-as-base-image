# Task 1
 1. First of all created a Dockerfile with nginx as base image
```
FROM nginx
```
 2. Built it using 
 ```
 docker build -t task1 .
 ```
 3.  Gave it a tag with my private docker repository
 ```
 docker image tag task1 mosakrmov01/task1:latest
 ```
 4. Pushed it into the repository
```
docker push mosakrmov01/task1:latest
```
