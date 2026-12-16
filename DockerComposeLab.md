# Docker and Docker Compose: Uptime Kuma

**CYB 2013 | Docker Assignment**  
**Shane Ferlicka**

## Introduction

Uptime Kuma is an open-source, self-hosted monitoring application that can monitor websites, servers, and network services. I chose this application because it is relevant to cybersecurity, network administration, and security operations.

This guide explains how to install Docker and deploy Uptime Kuma using Docker Compose on a Linux virtual machine hosted in Proxmox.

## Requirements

- A Linux virtual machine running in Proxmox
- Internet access to download packages and container images
- A user account with `sudo` privileges
- A web browser on a computer that can reach the VM

## Step 1: Install Docker

All commands in this guide should be run inside the Linux VM, not on the Proxmox host. 

For Arch Linux, update the system and install Docker and Docker Compose:

```bash
sudo pacman -Syu
sudo pacman -S docker docker-compose
```

## Step 2: Start and verify Docker

Start the Docker service and enable it to start automatically when the VM boots:

```bash
sudo systemctl enable --now docker
```

Verify that Docker and Docker Compose are installed:

```bash
sudo docker --version
sudo docker compose version
```

Run a test container to make sure Docker can download and run container images:

```bash
sudo docker run --rm hello-world
```

A successful test displays a message beginning with `Hello from Docker!`.

## Step 3: Create a project directory

Create a directory to store the Docker Compose configuration:

```bash
mkdir -p ~/uptime-kuma
cd ~/uptime-kuma
```

## Step 4: Create the Docker Compose file

Create a file named `docker-compose.yml`:

```bash
nano docker-compose.yml
```

Enter the following configuration:

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - uptime-kuma-data:/app/data

volumes:
  uptime-kuma-data:
```

Press `Ctrl + O`, then Enter to save the file. Press `Ctrl + X` to exit Nano.

The configuration uses the following settings:

| Setting | Description |
| --- | --- |
| `services` | Defines the application containers managed by Docker Compose. |
| `image` | Uses the published Uptime Kuma version 2 container image. |
| `container_name` | Names the container `uptime-kuma`. |
| `restart` | Restarts the container automatically unless it was explicitly stopped. |
| `ports` | Maps TCP port 3001 on the VM to port 3001 inside the container. |
| `volumes` | Stores application settings and monitoring data in a persistent Docker volume. |

A separate Dockerfile is not needed because this project uses an existing container image. The `docker-compose.yml` file contains the configuration required to deploy the application.

## Step 5: Start the container

From the project directory, run:

```bash
sudo docker compose up -d
```

Docker Compose downloads the Uptime Kuma image if needed, creates the container and its storage volume, and starts the application in the background. The `-d` flag means detached mode.


## Step 6: Access Uptime Kuma

Find the IP address of the Linux VM:

```bash
hostname -I
```

Replace `YOUR_VM_IP` with the actual IP address of the VM. Create an administrator account when prompted. 

## Step 7: Configure a monitor

To demonstrate the application, create an HTTP monitor for a public website:

1. Log in to the Uptime Kuma dashboard.
2. Click **Add New Monitor**.
3. Select **HTTP(s)** as the monitor type.
4. Enter `Google` as the friendly name.
5. Enter `https://www.google.com` as the URL.
6. Set the heartbeat interval to 60 seconds.
7. Save

Uptime Kuma will periodically send a request to the website and record its availability and response time. 

## Step 8: Manage the container

To stop the application:

```bash
sudo docker compose stop
```

To start it again:

```bash
sudo docker compose start
```


To recreate it:

```bash
sudo docker compose up -d
```

Do not use `docker compose down -v` unless you intend to delete the stored monitoring data and application configuration.

## Security considerations

The Compose configuration publishes port 3001 on the VM's network interfaces. For this lab, the application should remain on a private network and should not be exposed directly to the public internet. Restrict access using appropriate network and firewall controls. Do not include administrator passwords or other credentials in the GitHub repository or screenshots. 

## Files used

| File | Purpose |
| --- | --- |
| `docker-uptime-kuma.md` | Documentation for installing Docker and configuring Uptime Kuma. |
| `docker-compose.yml` | Configuration used by Docker Compose to deploy the application. |

## Conclusion

This project demonstrates how Docker and Docker Compose can be used to deploy a network monitoring application inside a Proxmox virtual machine. Docker packages the application and its dependencies, while Docker Compose provides a reusable configuration for deploying and managing the container. Persistent storage keeps the monitoring configuration available even if the container is recreated.

## References

- [Docker Engine installation documentation](https://docs.docker.com/engine/install/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Uptime Kuma GitHub repository](https://github.com/louislam/uptime-kuma)
- [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)
