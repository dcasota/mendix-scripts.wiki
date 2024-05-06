Developers with Mendix Studio on Windows typically want to test their applications dockerized on Windows and on Linux.

### Windows
On Microsoft Windows, install Docker Desktop https://docs.docker.com/desktop/install/windows-install/. Search for "Mendix" to find e.g. the sample.app-kubernetes.  

![image](https://github.com/dcasota/mendix-scripts/assets/14890243/e904f195-48a8-4645-8e63-0414767a9813)


### Linux
On Linux, it's a very similar provisioning, see e.g. https://docs.docker.com/desktop/install/ubuntu/.

## Mendix on Docker on Photon OS on WSL2
For mobile and web apps, it's not necessary to host a flavor of an operating system with UI. There are many approachs thinkable, e.g. Mendix on Windows Nano, Mendix on CBL-Mariner, Mendix on Ubuntu server. The actual recipe is at a very early stage and allows to make use of VMware Photon OS on WSL2.

# Prerequisites
- Laptop Lenovo Yoga Pro i9 on Microsoft Windows 11

- [Install Photon OS on WSL2](https://github.com/dcasota/photonos-scripts/wiki/Photon-OS-on-WSL2) on the laptop.

- On Photon OS on WSL2, check localhost connectivity e.g. through nginx container.

  ```
  sudo docker pull nginx
  sudo docker container run -p 80:80 --name nginx-container nginx
  # Open (in host browser) http://localhost
  ```

- Mendix docker buildpack requires docker-compose.
  ```
  cd $HOME
  sudo curl -SL https://github.com/docker/compose/releases/download/v2.27.0/docker-compose-linux-x86_64 -o /usr/local/bin/docker-compose
  sudo chmod a+x /usr/local/bin/docker-compose
  sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
  ```

- Also, install docker-buildx.
  ```
  cd $HOME
  sudo mkdir -p $HOME/.docker/cli-plugins
  sudo curl -SL https://github.com/docker/buildx/releases/download/v0.14.0/buildx-v0.14.0.linux-amd64 -o $HOME/.docker/cli-plugins/docker-buildx
  sudo chmod +x $HOME/.docker/cli-plugins/docker-buildx
  ```

- Now install Mendix docker buildpack. The actual latest TAG is v5.0.4. See https://github.com/mendix/docker-mendix-buildpack/tree/latest?tab=readme-ov-file#getting-started
  ```
  cd $HOME
  git clone --branch v5.0.4 --config core.autocrlf=false https://github.com/mendix/docker-mendix-buildpack
  cd docker-mendix-buildpack
  sudo test/integrationtest.sh
  ```

  
  ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/61e245f2-dde3-461f-9644-38140c3a5a7c)

  The test application has been successfully processed. [Docker-Mendix-BuildPack-Installation-Logfile.txt](https://github.com/dcasota/mendix-scripts/files/15219429/Docker-Mendix-BuildPack-Installation-Logfile.txt).

 
- Let's use the first created app (SLA Task App) from academy.mendix.com.

  In the free edition of Github, there are several upload limitations. The following recipe show how to store a Mendix App on Github.
  
   Clone the repository.
   ```
   PS C:\Users\dcaso> git clone https://github.com/dcasota/mendix-scripts
   Cloning into 'mendix-scripts'...
   remote: Enumerating objects: 12, done.
   remote: Counting objects: 100% (12/12), done.
   remote: Compressing objects: 100% (7/7), done.
   remote: Total 12 (delta 1), reused 0 (delta 0), pack-reused 0
   Receiving objects: 100% (12/12), 4.44 KiB | 1.11 MiB/s, done.
   Resolving deltas: 100% (1/1), done.
   PS C:\Users\dcaso> cd .\mendix-scripts\
   ```

   Good to know: For a deployment, you can create a deployment package of your app in Mendix Studio using F7.   
   ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/e57ed82d-538f-4e16-b8d5-ee0db5f07079)

   The generated output is a file with .mda extension.  .mda stands for "Mendix Deployment Archive".
   Be aware: It has nothing to do with the Microsoft Access Add-In extension type as depicted.
   ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/94bc1849-1e77-4163-a561-f8a1e09b9b19)

   Copy the SLA Task App to the directory e.g.
   ```
   PS C:\Users\dcaso\mendix-scripts> copy "C:\Users\dcaso\Mendix\SLA Task app-main\releases\SLA Task app_1.0.0.607da0dc.mda" "SLA Task app_1.0.0.607da0dc.mda"
   ```

   Proceed with the following steps.
   ```
   PS C:\Users\dcaso\mendix-scripts> git config --global user.email "you@example.com"
   PS C:\Users\dcaso\mendix-scripts> git config --global user.name "Your Name"
   PS C:\Users\dcaso\mendix-scripts> git add .
   PS C:\Users\dcaso\mendix-scripts> git commit -m "SLA Task App from academy.mendix.com added."
   [main 60df344] SLA test app from academy.mendix.com added.
    1 file changed, 0 insertions(+), 0 deletions(-)
    create mode 100644 SLA_Task_App.mpk
   PS C:\Users\dcaso\mendix-scripts> git push origin
   info: please complete authentication in your browser...
   Enumerating objects: 4, done.
   Counting objects: 100% (4/4), done.
   Delta compression using up to 20 threads
   Compressing objects: 100% (3/3), done.
   Writing objects: 100% (3/3), 49.36 MiB | 2.94 MiB/s, done.
   Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
   To https://github.com/dcasota/mendix-scripts
      66a500c..60df344  main -> main
   PS C:\Users\dcaso\mendix-scripts>
   ```
   The uploaded Mendix package file is available on `https://github.com/dcasota/mendix-scripts/blob/main/SLA%20Task%20app_1.0.0.607da0dc.mda`.

- (DOES NOT WORK YET) With respect to the recipe `tests/integrationtest.sh, we use a similar approach to download and start the Mendix SLA Task App.

   ```
   echo "Downloading project"
   sudo mkdir -p downloads build
   sudo curl -L https://github.com/dcasota/mendix-scripts/blob/main/SLA%20Task%20app_1.0.0.607da0dc.mda -o downloads/SLA_Task_App.mpk
   sudo unzip downloads/SLA_Task_App.mpk -d build/

   echo "Building app rootfs"
   docker build -t mendix-rootfs:app -f rootfs-app.dockerfile .

   echo "Building builder rootfs"
   docker build -t mendix-rootfs:builder -f rootfs-builder.dockerfile .

   echo "Building SLA Task App"
   export BUILDPACK_VERSION="v5.0.4"
   docker build \
        --build-arg BUILD_PATH=build \
        --build-arg BUILDER_ROOTFS_IMAGE=mendix-rootfs:builder \
        --build-arg ROOTFS_IMAGE=mendix-rootfs:app \
        -t mendix-testapp:$BUILDPACK_VERSION .
   ```
