# Docker Deployment Commands

## Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
```

**Note:** Log out and log back in after adding user to docker group.

## Configure Security Group (Firewall)

1. Go to **EC2 Console** → **Security Groups**
2. Select your instance's security group
3. Click **Edit inbound rules**
4. Click **Add rule**
   - Type: **HTTP**
   - Protocol: **TCP**
   - Port range: **80**
   - Source: **0.0.0.0/0**
5. Click **Save rules**

**Important:** Keep both SSH (port 22) and HTTP (port 80) rules enabled.

## Clone Repository

```bash
git clone https://github.com/Eldorado5002/AWSdeploy.git
cd AWSdeploy
```

## Build and Run Docker Container

```bash
docker build -t se-lab-webapp .
docker run -d -p 80:80 --name webapp se-lab-webapp
```

## Verify Container is Running

```bash
docker ps
```

## Get Public IP

```bash
curl http://checkip.amazonaws.com
```

## Access the Application

Open browser: `http://YOUR_PUBLIC_IP`

## Useful Docker Commands

```bash
# View logs
docker logs webapp

# Stop container
docker stop webapp

# Start container
docker start webapp

# Restart container
docker restart webapp

# Remove container
docker rm -f webapp

# Rebuild after code changes
docker build -t se-lab-webapp .
docker rm -f webapp
docker run -d -p 80:80 --name webapp se-lab-webapp
```
