# KrishiConnect – AWS Two-Tier Cloud Deployment

**A hands-on AWS Cloud Engineering project demonstrating the deployment of a MERN Stack application using a custom VPC, public and private subnets, EC2 instances, Nginx reverse proxy, and MongoDB.**

## Project Overview

KrishiConnect is a farmer-to-buyer organic marketplace application. This repository documents its deployment and AWS infrastructure.

The main objective was to deploy the frontend and backend separately, configure private network communication, and understand real-world AWS networking and Linux server administration.

**Application Source Code:** [KrishiConnect – MERN Stack](https://github.com/DipeshDhakad/KrishiConnect)

## AWS Architecture

### Two-Tier Deployment

**Tier 1 – Frontend**
- Amazon EC2 in a public subnet.
- React production build.
- Nginx web server.
- Nginx reverse proxy for backend API and Socket.IO requests.

**Tier 2 – Backend and Database**
- Separate Amazon EC2 in a private subnet.
- Node.js and Express.js backend.
- MongoDB database.
- Backend accessed through the frontend server using its private IP.

### Architecture Diagram

Architecture diagram will be added here:
## AWS Architecture
![AWS Two-Tier Architecture](architecture/aws-2-tier-architecture.png)
`architecture/aws-2-tier-architecture.png`

## AWS Infrastructure

| AWS Component | Configuration |
|---|---|
| VPC | `dps-dkd-vpc` |
| VPC CIDR | `10.0.0.0/16` |
| Public Subnet | `10.0.1.0/24` |
| Private Subnet | `10.0.2.0/24` |
| Internet Gateway | `dps-dkd-igw` |
| Public Route Table | `dps-dkd-public-rt` |
| Private Route Table | `dps-dkd-private-rt` |
| Frontend EC2 | `dps-dkd-frontend-ec2` |
| Backend EC2 | `dps-dkd-backend-ec2` |
| Frontend Security Group | `dps-dkd-frontend-sg` |
| Backend Security Group | `dps-dkd-backend-sg` |
| NAT Gateway | `dps-dkd-nat-gateway` |

## Technologies and Tools

- **Cloud:** Amazon Web Services (AWS)
- **Compute:** Amazon EC2
- **Networking:** VPC, Subnets, Internet Gateway, NAT Gateway, Route Tables
- **Security:** AWS Security Groups, SSH
- **Operating System:** Ubuntu Linux
- **Web Server:** Nginx
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Real-Time Communication:** Socket.IO
- **Version Control:** Git and GitHub

## Deployment Workflow

1. Created a custom VPC with a dedicated CIDR range.
2. Created public and private subnets.
3. Attached an Internet Gateway to the VPC.
4. Configured public and private route tables.
5. Created Security Groups for frontend and backend EC2 instances.
6. Launched separate EC2 instances in their respective subnets.
7. Configured SSH access from the frontend server to the private backend.
8. Installed Node.js, MongoDB, and backend dependencies.
9. Deployed the React production build on the frontend instance.
10. Configured Nginx to serve the frontend and proxy API and Socket.IO traffic.
11. Configured the backend as a systemd service.
12. Tested frontend-to-backend private network communication and application access.

## Nginx Reverse Proxy

Nginx was configured to serve the React production build and forward backend requests to the private EC2 instance.

Example configuration:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}

location /api/ {
    proxy_pass http://BACKEND_PRIVATE_IP:5000;
}

location /socket.io/ {
    proxy_pass http://BACKEND_PRIVATE_IP:5000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

Replace `BACKEND_PRIVATE_IP` with the backend instance's private IP when using this configuration.

## Security Implementation

- Frontend and backend deployed on separate EC2 instances.
- Backend instance does not have a public IPv4 address.
- SSH access to the backend is restricted to the frontend Security Group.
- Backend API port 5000 is allowed from the frontend Security Group.
- MongoDB is not exposed to the public internet.
- Environment variables are used for application secrets.
- Private SSH keys and `.env` files are excluded from version control.

## Repository Structure

```text
KrishiConnect-AWS-Deployment/
│
├── README.md
│
├── architecture/
│   └── aws-2-tier-architecture.png
│
├── screenshots/
│
├── documentation/
│
└── configs/
    └── nginx.conf
```

## Project Outcomes

Through this hands-on deployment, I gained practical experience in:

- AWS VPC and subnet design.
- Public and private network configuration.
- EC2 provisioning and Linux administration.
- Security Group configuration.
- Private EC2 connectivity using SSH.
- Nginx web server and reverse proxy configuration.
- Deploying a Node.js backend as a Linux systemd service.
- Connecting frontend and backend across subnets.
- Deploying a full-stack application on AWS.

## Future Improvements

- Custom domain and DNS configuration.
- HTTPS using an SSL certificate.
- Automated deployment using CI/CD.
- Monitoring and centralized logging.
- Database backup and recovery.

## Related Repository

**Application Source Code:** [KrishiConnect – MERN Stack](https://github.com/DipeshDhakad/KrishiConnect)

---

**Author:** Dipesh Dhakad

[GitHub](https://github.com/DipeshDhakad) | [LinkedIn](https://www.linkedin.com/in/dipesh-dhakad-83870b255/)
