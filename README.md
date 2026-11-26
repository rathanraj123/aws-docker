# AWS Docker Demo

A tiny static website served by Nginx inside a Docker container. It is designed for a simple first deployment on AWS EC2.

## 1. Run locally

Install and start Docker, then run these commands from this project folder:

```bash
docker build -t aws-docker-demo .
docker run -d --name aws-docker-demo -p 8080:80 aws-docker-demo
```

Open **http://localhost:8080**.

To stop and remove the container:

```bash
docker stop aws-docker-demo
docker rm aws-docker-demo
```

## 2. Deploy on AWS EC2 (Ubuntu)

1. Launch an Ubuntu EC2 instance.
2. In its security group, allow inbound **HTTP (TCP 80)** from `0.0.0.0/0`. Restrict **SSH (TCP 22)** to your own IP.
3. Connect to the instance using SSH.
4. Install Docker:

```bash
sudo apt update
sudo apt install docker.io git -y
sudo systemctl enable --now docker
```

5. Clone this repository and build the image:

```bash
git clone https://github.com/rathanraj123/aws-docker.git
cd aws-docker
sudo docker build -t aws-docker-demo .
```

6. Start the website on port 80:

```bash
sudo docker run -d --name aws-docker-demo -p 80:80 --restart unless-stopped aws-docker-demo
```

Open **http://YOUR_EC2_PUBLIC_IP** in your browser.

## Useful Docker commands

```bash
sudo docker ps
sudo docker logs aws-docker-demo
sudo docker stop aws-docker-demo
sudo docker start aws-docker-demo
```
