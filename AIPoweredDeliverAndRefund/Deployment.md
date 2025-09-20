# Deployment Guide: AWS (EC2) + React Native Frontend

## 1. Deploy Backend on AWS EC2

### a. Launch an EC2 Instance
- Go to [AWS EC2 Console](https://console.aws.amazon.com/ec2/).
- Launch a new Ubuntu Server instance.
- Open ports **22** (SSH) and **8000** (FastAPI) in the security group.

### b. Connect to Your Instance
```bash
ssh -i /path/to/your-key.pem ubuntu@your-ec2-public-dns
```

### c. Install Dependencies
```bash
sudo apt update
sudo apt install python3-pip python3-venv git
```

### d. Clone Your Repository
```bash
git clone https://github.com/yourusername/your-repo.git
cd your-repo/backend/elasticiApi
```

### e. Set Up Virtual Environment & Install Python Packages
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### f. Set Environment Variables
- Copy your `.env` file to the server (or create it manually).

### g. Run FastAPI with Uvicorn
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```
- Your API is now accessible at `http://<EC2_PUBLIC_IP>:8000`.

### h. (Optional) Use a Process Manager
For production, use [pm2](https://pm2.keymetrics.io/) or [gunicorn](https://gunicorn.org/) with [nginx](https://nginx.org/) as a reverse proxy.

---

## 2. Connect React Native App to AWS Backend

### a. Update API URL
- In `frontend/MyApp/services/api.js`, set the base URL to your EC2 public IP:
  ```js
  export const API_BASE_URL = "http://<EC2_PUBLIC_IP>:8000";
  ```

### b. Rebuild and Run the App
```bash
cd frontend/MyApp
npx expo start
```
- The app will now communicate with your AWS-hosted backend.

---

## 3. (Optional) Secure Your Deployment

- Use HTTPS (set up SSL with nginx or AWS Load Balancer).
- Restrict security group ports to only necessary IPs.
- Store secrets securely (never commit `.env` to git).

---

## 4. (Optional) Deploy Frontend as Web

If you want to deploy a web version:
- Run `npx expo export:web` in `frontend/MyApp`.
- Host the output on AWS S3 + CloudFront or another static hosting service.

---

**Tip:**  
For persistent backend processes, consider using [tmux](https://github.com/tmux/tmux/wiki) or [screen](https://www.gnu.org/software/screen/) to keep your server running after SSH disconnects.

