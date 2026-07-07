# WorkVault: Tax Workflow & Document Management Platform

WorkVault is a workflow management and secure document storage platform built for accountancy firms and tax practitioners.

It addresses the "structural talent problem" in the tax profession by providing pre-configured workflows and automation that reduces administrative overhead. This approach allows firms to reallocate senior staff to high-value advisory work while supporting ongoing employee skill development through an automated system that collects professional training course data.

WorkVault is designed as a data intensive application able to handle numerous files of jobs of clients of accountancy firms, as depicted: 

<p align="center">
    <img src="assets/Data_intensity_diagram.png" alt="Data intensity diagram" width="600">
</p>

## Core Features

- Structured UK Corporate Tax Workflows: Pre-configured pipelines from planning through to final submission.
- Document Version Control: Integrated file history at every workflow stage to support contemporaneous records for audits/enquiries.
- Real-Time Dashboards: Low-latency updates for job assignments and status changes.
- Intelligent Search: Superior search capabilities able to handle typos and large datasets.
- Automated CPD Course Discovery: Professional development course list updated daily.
- Secure Multi-Tenancy: Strict data segregation between different tax practices.

## Architecture / Technology Stack

WorkVault follows a cloud-native microservice architecture to ensure independent scalability, resilience and modularity.

- **Django** microservices
- **React** frontend
- **Nginx** as a reverse proxy
- **PostgreSQL** databases
- **AWS S3** for file storage
- RabbitMQ for event-based communication
- Celery workers for background processing
- Selenium and Scrapy for web spidering
- WebSockets for real-time dashboards
- Elasticsearch for indexing and querying
- Altcha widget for bot protection

<p align="center">
    <img src="assets/Architecture_diagram.png" alt="Architecture diagram" width="600">
</p>

## Repository Layout

- `backend1/` - Jobs service: manages job/task workflows and client information
- `backend2/` - Search service: provides job indexing and fuzzy query capabilities through Elasticsearch
- `backend3/` - Files service: handles document storage, versioning, and file-related actions
- `backend4/` - Courses web spider service: crawls and collects CPD course data
- `backendauth/` - User Authentication service: manages users, permissions, and login process
- `frontend/` - Frontend: React application served behind Nginx
- `deploy.py` - Local deployment script with one command  

## Local Deployment

### Prerequisites
- Docker Desktop installed and running
- Docker Compose available
- Python3
- Fully populated `.env` file at the repository root

### Start the Platform
From the repository root, run:

```bash
./deploy.py
```
The deployment script creates a staff user with:

- Username: `workvault`
- Password: `workvault`

### Accessing the Application

After deployment, the system is available through Nginx at:

- `http://localhost`

### Initial Setup Flow

To explore the full system functionality, follow this process:

1. On the Login page, log in as the `workvault` (Software Staff) user.
2. Add a new tax practice via the admin interface, then log out.
3. Register a new user (a Tax Practice employee) using the exact practice name created in Step 2.
4. Log back in as the `workvault` user to approve the new user.
5. Set permissions: Check Active (for standard access) or both Active and Practice Superuser for full tax practice management, then log out.
6. Log in as the newly created user to begin managing clients and tax jobs.

### Stopping the System

To terminate the program, run:
```bash
docker compose down
```