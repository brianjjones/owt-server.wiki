# Creating an application with owt-server
## Things your application needs
* **Dockerfile**: Your Dockerfile should copy your application's files to the current directory of the owt-server Docker image. Here is a simple example.
```
FROM owt-server:latest

# Copy your app files to the current directory and install required packages.
COPY your_app_dirctory/. ./
RUN npm install
```

* **package.json**: Needs to contain a 'main' value indicating what to use as the application's main JavaScript file. This is the file that will be run by node.
```
{
  "name": "your_app",
  "version": "0.0.0",
  "dependencies": {
    "body-parser": "^1.19.0",
    "express": "^4.17.1",
    "fs": "0.0.1-security",
  }
  "description": "A WebRTC sample application",
  "main": "your_main.js"
}
```

* **docker-compose.yml**: Needs to contain commands to start owt-server and the services it needs to run. An example would be:
```
    command: sh -c "service mongodb start
                    && service rabbitmq-server start
                    && cd /owt-server/dist/bin && ./init-all.sh
                    && ./start-all.sh && sleep infinity"
```

## How to build the Docker image
Run the script build_server.sh and pass your application's file path using -p. You can chose your Docker image name by using -i, otherwise it will be called owt-server-conference. You can also make the build run with --no-cache by using the -n flag.
```
./owt-server/docker/conference/build_server.sh -p ~/your_app_dir/ -i your_image_name
```

Now you should be able to start your Docker image using docker-compose up.

## Possible Issues
In order for mongodb and rabbitmq-server to work inside Docker, they can't be running on your host machine. Make sure and kill them first before running your image, otherwise it will fail.
