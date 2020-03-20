# Creating an application with owt-server
## Things your application needs
**Dockerfile**: Your Dockerfile should copy your application's files to the current directory of the owt-server Docker image. Here is a simple example.
```
FROM owt-server:latest

# Copy your app files to the current directory and install required packages.
COPY your_app_dirctory/. ./
RUN npm install
```