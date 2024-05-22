[Tanzu Application Service (TAS)](https://docs.vmware.com/en/VMware-Tanzu-Application-Service/index.html) allows you to develop and deploy apps to public and private clouds extensibly, automatically, and flexibly from Tanzu Operations Manager. This capability is a big plus for [Mendix](www.mendix.com) enterprise applications, too. TAS for VMs is certified by the Cloud Foundry Foundation. 

Typically, Mendix developers do not need much to know about VMware Tanzu. They simply want to test their applications and are glad to make use of [Cloud Foundry](https://docs.mendix.com/developerportal/deploy/cloud-foundry-deploy/).

For a very simple Ops prequel use case, the following wiki entry contains a step-by-step-guide to make run a Mendix application on Docker, primarily focussed on Docker on Photon OS (on WSL2).


### Windows
On Microsoft Windows, simply install Docker Desktop https://docs.docker.com/desktop/install/windows-install/. Search for "Mendix" to find e.g. the sample.app-kubernetes for testing purposes.

![image](https://github.com/dcasota/mendix-scripts/assets/14890243/e904f195-48a8-4645-8e63-0414767a9813)


### Linux
On Linux, it's a very similar provisioning, see e.g. https://docs.docker.com/desktop/install/ubuntu/.

## Mendix on Docker on Photon OS on WSL2
For mobile and web apps, it's not necessary to host a flavor of an operating system with UI. There are many alternatives, e.g. Mendix on Windows Nano, Mendix on CBL-Mariner, Mendix on Ubuntu server, Mendix on Redhat enterprise server, etc. The actual recipe is at a very early stage and allows to make use of VMware By Broadcom Photon OS on WSL2.

Photon OS is an open-source, secure and small Linux distro. The closed-source, commercial version is used in many VMware By Broadcom virtual appliances such as VCSA, vSphere replication, skyline health, etc.

Good to know: Mendix x86_64 applications can run on docker using the [Mendix BuildPack](https://github.com/mendix/docker-mendix-buildpack). Its root file system for apps and builder is based on Redhat's Universal Base Image (ubi8) minimal:latest.

# Prerequisites
- Laptop Lenovo Yoga Pro i9 on Microsoft Windows 11

- Mendix Studio, compatible to your Mendix App: I used Mendix Studio 10.0.0 as recommended for the https://academy.mendix.com course.

- Your packaged Mendix App. Let's use the first created app (SLA Task App) from the https://academy.mendix.com course.

   For a deployment, create a deployment package of your app in Mendix Studio using F7.   
   ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/e57ed82d-538f-4e16-b8d5-ee0db5f07079)

   The generated output is a file with .mda extension.  .mda stands for "Mendix Deployment Archive".
   Be aware: It has nothing to do with the Microsoft Access Add-In extension type as depicted.
   ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/94bc1849-1e77-4163-a561-f8a1e09b9b19)

- For reproducibility purposes, this github repository is used as an upload for the packaged Mendix App.

  Good to know: In the free edition of Github, there are several upload limitations. The following recipe shows how to store a Mendix App on Github.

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
   PS C:\Users\dcaso\mendix-scripts> git config --global user.email "you@example.com"
   PS C:\Users\dcaso\mendix-scripts> git config --global user.name "Your Name"
   ```
 
   Copy the .mda file to the directory e.g.
   ```
   PS C:\Users\dcaso\mendix-scripts> copy "C:\Users\dcaso\Mendix\SLA Task app-main\releases\SLA Task app_1.0.0.84822022.mda"
   ```

   Proceed with the following steps.
   ```
   PS C:\Users\dcaso\mendix-scripts> git add .
   PS C:\Users\dcaso\mendix-scripts> git commit -m "SLA Task App created during studies from academy.mendix.com added."
   [main b1c6146] SLA Task App created during studies from academy.mendix.com added.
    1 file changed, 0 insertions(+), 0 deletions(-)
    create mode 100644 SLA Task app_1.0.0.84822022.mda
   PS C:\Users\dcaso\mendix-scripts> git push origin
   Enumerating objects: 4, done.
   Counting objects: 100% (4/4), done.
   Delta compression using up to 20 threads
   Compressing objects: 100% (3/3), done.
   Writing objects: 100% (3/3), 53.26 MiB | 5.70 MiB/s, done.
   Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
   remote: Resolving deltas: 100% (1/1), completed with 1 local object.
   remote: warning: See https://gh.io/lfs for more information.
   remote: warning: File SLA Task app_1.0.0.84822022.mda is 53.39 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
   remote: warning: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
   To https://github.com/dcasota/mendix-scripts
      aff20f1..b1c6146  main -> main
   PS C:\Users\dcaso\mendix-scripts>
   ```

   The uploaded Mendix package file is available on `https://github.com/dcasota/mendix-scripts/raw/main/SLA%20Task%20app_1.0.0.84822022.mda`.

- To make run the Mendix App as docker container on Linux, we [install Photon OS on WSL2](https://github.com/dcasota/photonos-scripts/wiki/Photon-OS-on-WSL2) on the laptop.

  Login e.g. with
  ```
  $distroname="Ph5"
  $ROOTLESS_USER="dcaso"
  wsl -d $distroname -u $ROOTLESS_USER -e /bin/bash
  ```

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
  sudo tests/integrationtest.sh
  ```
  
  ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/61e245f2-dde3-461f-9644-38140c3a5a7c)

  The Mendix buildpack built-in test application has been successfully processed. [Docker-Mendix-BuildPack-Installation-Logfile.txt](https://github.com/dcasota/mendix-scripts/files/15219429/Docker-Mendix-BuildPack-Installation-Logfile.txt).

# Mendix App docker build
Building a Mendix App docker container is described in https://github.com/mendix/docker-mendix-buildpack.
With respect to the built-in test application and recipe `tests/integrationtest.sh`, here a similar approach to download the Mendix SLA Task App, to populate the root file system and to process docker build on Linux.

   1. On VMware By Broadcom Photon OS on WSL2, first we download the packaged Mendix App which has been uploaded to the github repository.  
 
      ```
      echo "Downloading project"
      sudo mkdir -p downloads build
      sudo curl -L https://github.com/dcasota/mendix-scripts/raw/main/SLA%20Task%20app_1.0.0.84822022.mda -o downloads/SLA_Task_App.mda
      sudo unzip downloads/SLA_Task_App.mda -d build/
      ```
   
   2. We need to build the app rootfs and the builder rootfs.  

      ```
      echo "Building app rootfs"
      sudo docker build -t mendix-rootfs:app -f rootfs-app.dockerfile .

      echo "Building builder rootfs"
      sudo docker build -t mendix-rootfs:builder -f rootfs-builder.dockerfile .
      ```

   3. Now, we can build the Mendix App.  

      Important: Accordingly to https://github.com/mendix/docker-mendix-buildpack/issues/191, there is an issue with cloud foundry build pack. I had a similar issue and noticed that the built-in cf_build_pack version used was 5.0.9. Therefore in `docker build` see `--build-arg CF_BUILDPACK=v5.0.16`.

      ```
      echo "Building SLA Task App"
      export BUILDPACK_VERSION="v1.0.0"
      # Important: In docker build tag naming only lower case is allowed.
      sudo docker build \
           --build-arg BUILD_PATH=build \
           --build-arg ROOTFS_IMAGE=mendix-rootfs:app \
           --build-arg BUILDER_ROOTFS_IMAGE=mendix-rootfs:builder \
           --build-arg CF_BUILDPACK=v5.0.16 \
           --tag sla_task_app:$BUILDPACK_VERSION .
      ```

   4. Run the dockerized application.  

      The SLA Task App uses the built-in database.

      ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/81c8ecd5-cdcd-4a0f-9c89-3a715249f4ee)
   
      In Mendix, the default database is HSQLDB.
      Hence, from a service yaml file perspective, the configuration is quite simple.
      
      ```
      sudo cat <EOFInstall | sudo tee docker-compose-sla_task_app.yml
      version: "1.0.0"

      services:
          mendixapp:
              image: sla_task_app:$BUILDPACK_VERSION
              healthcheck:
                  test: ["CMD", "curl", "-f", "http://localhost"]
                  interval: 15s
                  retries: 2
                  start_period: 10s
                  timeout: 3s
              environment:
                  ADMIN_PASSWORD: Password123!
                  MXRUNTIME_DatabaseType: HSQLDB
                  DATABASE_ENDPOINT: 'jdbc:hsqldb:file:~/data/database/db:mem:mendix'
                  MXRUNTIME_DatabaseJdbcUrl: 'jdbc:hsqldb:file:~/data/database/db:mem:mendix'
              ports:
                  - 8080:8080
              # restart: always
      EOFInstall
      sudo docker-compose -f docker-compose-sla_task_app.yml up
      ```

      The dockerized application starts successfully.

   5. Start a web browser on Windows to 127.0.0.1:8080.  

      ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/0203f9cd-59ef-4cfe-a604-d70e86e353e2)

      Login with the specified admin credentials.


# Troubleshooting

## Admin Password issue

Actually, docker start fails, see [Docker-Mendix-SLA-TaskApp-AdminPwdIssue-Logfile.txt](https://github.com/dcasota/mendix-scripts/files/15223616/Docker-Mendix-SLA-TaskApp-AdminPwdIssue-Logfile.txt). The admin user credentials seem to be wrong. On the Mendix community, there is a thread with a similar issue content, see https://community.mendix.com/link/space/app-development/questions/113715.

I've specified another password for the MxAdmin, but this didn't help yet.  

The root cause is by design.

![image](https://github.com/dcasota/mendix-scripts/assets/14890243/53ea4d3f-b714-4418-acaa-473bd2056a92)

In addition, specify an administrator user and password.

![image](https://github.com/dcasota/mendix-scripts/assets/14890243/17c694d3-58b8-4487-8c10-4cb5aba4aefd)

Commit the local changes. Then, publish. Afterwards, create a new deployment package. Don't forget to use the deployment package in Step1.

# Further considerations

The first attempt to build and run the Mendix App seems quite straightforward.

However, there are quite a few tests and steps missing, such as:

- In Mendix Studio, see [warnings.csv](https://github.com/dcasota/mendix-scripts/files/15225608/Error.list.export.2024-05-06_21-37-35.csv)

- In Mendix studio, application security is disabled. Enabling application security leads to compiling issues which have to be solved first.
    ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/43b1b46e-dd01-452e-8615-ea50ea449793)

- The web application content and as example the correct behavior of the application RBAC hasn't been tested yet.

- Performance impact using WSL2
  The vmmemWSL process consumes about 4gb ram without any applied optimizations.
   ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/70906a56-ab86-40ee-b8bf-623b532b7fdf)

- On Photon OS, see [creation output](https://github.com/dcasota/mendix-scripts/files/15225584/Docker-Mendix-SLA-TaskApp-Logfile.txt)    
  The following errors and warnings have to be negotiated.  
    `WARN[0000] /home/dcaso/docker-mendix-buildpack/docker-compose-sla_task_app.yml: 'version' is obsolete`  
    `WARNING: CF_INSTANCE_INDEX environment variable not found, assuming cluster leader responsibility...`  
    `WARNING: External file store not configured.`  
    `ERROR: Executing start did not succeed: result: 3, message: The database has to be updated.`  
    `WARNING: Prefs file removed in background /opt/mendix/build/.java/.userPrefs/com/mendix/core/prefs.xml`  
    `WARNING - LicenseService: The runtime has been started using a trial license`  
    `WARNING - Core: MxAdmin user with username 'Administrator' does not exist!`  
    `WARNING - MendixSSO: NOT starting MendixSSO request handlers, as it is disabled by the configuration`  
    `ERROR - Connector: 404 - file not found for file: mxdevtools/`  

- On Photon OS, `journalctl` content should be observed.  

- Application resource performance footprint  

  Using top inside Photon OS, the application resource performance footprint should be examined.  

   ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/10e9a129-3195-4801-b048-5aa122e841c6)  

- Docker insights and application logfiles  
  I didn't took the time yet to expose logfiles for further analytics.
