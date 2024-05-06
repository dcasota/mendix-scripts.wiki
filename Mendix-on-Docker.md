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
