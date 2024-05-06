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

- Now let's install Mendix docker buildpack. The actual latest TAG is v5.0.4. See https://github.com/mendix/docker-mendix-buildpack/tree/latest?tab=readme-ov-file#getting-started
  ```
  cd $HOME
  git clone --branch v5.0.4 --config core.autocrlf=false https://github.com/mendix/docker-mendix-buildpack
  cd docker-mendix-buildpack
  sudo test/integrationtest.sh
  ```

  
  ![image](https://github.com/dcasota/mendix-scripts/assets/14890243/61e245f2-dde3-461f-9644-38140c3a5a7c)

  The test application has been successfully processed. [Docker-Mendix-BuildPack-Installation-Logfile.txt](https://github.com/dcasota/mendix-scripts/files/15219429/Docker-Mendix-BuildPack-Installation-Logfile.txt).

  