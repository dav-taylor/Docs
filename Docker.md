## Docker example with dotnet SDK container

Pull a container:
```
docker pull mcr.microsoft.com/dotnet/sdk:latest
```
- Downloads the container to the local host.

Launching a container from an image with an interactive bash shell:
```
docker run -it mcr.microsoft.com/dotnet/sdk:latest /bin/bash
```
- This will launch the container with an interactive terminal but no port or directory mappings.

Example with port and directory mappings:
```
docker run --rm -it -p 8080:8080 -v .:/app -w /app mcr.microsoft.com/dotnet/sdk:latest /bin/bash
```
- Warning: This example maps the **current** directory via ```.:/app```, thus ensure you are not accidentally running this command from your home directory.
- ```--rm``` deletes the container immediately on exit.  Without this the container will stay until it is deleted.
- ```-it``` provides an interactive terminal or just ```-i``` provides interactivity but without the TTY formatter.
- ```-p 8080:8080``` maps host port 8080 to container port 8080
- ```-v .:/app``` maps the current directory ```.``` to ```/app``` in the container.
- ```-w /app``` opens the container in that working directory
- ```mcr.microsoft.com/dotnet/sdk:latest``` is the image (downloaded if needed)
- ```/bin/bash``` is the process launched on start

Note that you will need to make sure any asp.net server uses the containers mapped port using either something like ```"Urls": "http://*:8080"``` in appsettings.json or pass in an environment variable when starting the container.  You could use ```-e ASPNETCORE_URLS=http://+:8080``` or ```-e ASPNETCORE_HTTP_PORTS=8080```.  However note that ```dotnet run``` will usually use the url defined in launchSettings.json, so to override you can use ```dotnet run --urls "http://*:8080"``` or launch directly from the built output, which defaults to port 8080 on modern dotnet.

Remember container images are constructed from a stack of read-only layers.  Modifications to container files do not change the base image and instead create a highly efficient diff to a temp file that is deleted when the container is removed.  You would usually open the container with a mapped path on the host using ```-v .:/app``` for any mutable data, and the security implementation constrains the container to only access files inside that path.  
Note that if creating your own containers using a Dockerfile, you want the less volatile layers as the early layers, and the more volatile ones last.  This is because the layers are linked via cryptographic signature, so lower layer updates require the whole chain to be rebuilt.

Tip: It is common with containers to use an SDK image for the build process (say of a .NET project), but then copy the output to a lightweight runtime container that might be 200 MB instead of 1 GB+).

If there are running containers you can list them:
```
docker ps
```
Then you can jump into a running container using:
```
docker exec -it <container_name_or_id> /bin/bash
```
Exit a container by typing ```exit```.  If you used docker run, exiting will stop the container. If you used docker exec, the container will safely keep running in the background.

## Editor
Note: Probably the simplest temp editor to install would be ```apt-get install nano```
But if you prefer the new RUST based Microsoft Edit use:
```
curl -sL https://github.com/microsoft/edit/releases/download/v2.0.0/edit-2.0.0-x86_64-linux-gnu.tar.gz | tar -xz -C /usr/local/bin
```

## Dockerfile
To create your own local image layered on top of an existing image you create a blank directory with a ***dockerfile*** inside (no extension).  Here is an example to package in the above edit command:
```
# Step 1: Use the official .NET SDK image as the base
FROM mcr.microsoft.com/dotnet/sdk:latest

## Step 1b if needed: Install curl to download the editor if not already part of base image
## RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

# Step 2: Download and extract the edit app into the system PATH
RUN curl -sL https://github.com/microsoft/edit/releases/download/v2.0.0/edit-2.0.0-x86_64-linux-gnu.tar.gz | tar -xz -C /usr/local/bin

# Step 3: Set the default command to start bash
CMD ["/bin/bash"]
```
Note that instead of ```CMD ["/bin/bash"]``` you could have used ```ENTRYPOINT ["dotnet", "YourAppName.dll"]``` if you just wanted to directly launch the app.  CMD is just what is executed if nothing else is supplied via the docker run command, so you could even use both:
```
ENTRYPOINT ["dotnet"]
CMD ["--help"]
```
You then need to compile it into an image using ```docker build -t my-dotnet-sdk:latest .``` and it can now be run from any directory using ```docker run -it my-dotnet-sdk:latest``` and the editor will be baked in and the final command means ```/bin/bash``` will be automatically launched.

The example above was based on a large 1.2 GB base SDK image ```mcr.microsoft.com/dotnet/sdk:latest``` but if the SDK is not required you can use the smaller 300 MB runtime image ```mcr.microsoft.com/dotnet/runtime:latest``` or the even smaller 140 MB ```mcr.microsoft.com/dotnet/runtime:10.0-noble-chiseled``` image.  
Note the chiseled image does not include curl or wget or bash, so is completely locked down.  The chiseled image would be more for directly running an application on load, and the lack of other tools reduced security exposure.  The absolutely smallest images are ```mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled``` which are around 20 MB (only 11 MB compressed) and can only be used by AOT'd dotnet apps as they do not contain the runtime.
