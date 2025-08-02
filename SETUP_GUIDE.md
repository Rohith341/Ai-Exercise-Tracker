# AI Fitness Tracker - Setup Guide for Different Systems

## Prerequisites

### All Systems
- **Python 3.8+** (3.11 recommended)
- **MongoDB** (local or cloud)
- **Webcam** (for live exercise tracking)
- **Git** (to clone the repository)

---

## 🪟 Windows Setup

### 1. Install Python
```bash
# Download from https://python.org/downloads/
# Or use winget:
winget install Python.Python.3.11
```

### 2. Install MongoDB
```bash
# Download from https://mongodb.com/try/download/community
# Or use chocolatey:
choco install mongodb
```

### 3. Clone and Setup Project
```bash
# Clone the repository
git clone <repository-url>
cd ai_fitness_tracker

# Create virtual environment
python -m venv venv

# Activate virtual environment (PowerShell)
.\venv\Scripts\Activate.ps1

# If PowerShell execution policy blocks activation:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Install dependencies
pip install -r requirements.txt
```

### 4. Start MongoDB
```bash
# Start MongoDB service
mongod

# Or if installed as a service:
net start MongoDB
```

### 5. Run the Application
```bash
# Terminal 1 - Start Backend
cd backend
python -m uvicorn main:app --host 127.0.0.1 --port 8000

# Terminal 2 - Start Frontend
cd frontend
streamlit run app.py
```

---

## 🐧 Linux (Ubuntu/Debian) Setup

### 1. Install Python
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

### 2. Install MongoDB
```bash
# Import MongoDB GPG key
wget -qO - https://www.mongodb.org/static/pgp/server-7.0.asc | sudo apt-key add -

# Add MongoDB repository
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

# Install MongoDB
sudo apt update
sudo apt install mongodb-org

# Start MongoDB
sudo systemctl start mongod
sudo systemctl enable mongod
```

### 3. Clone and Setup Project
```bash
# Clone the repository
git clone <repository-url>
cd ai_fitness_tracker

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 4. Run the Application
```bash
# Terminal 1 - Start Backend
cd backend
python -m uvicorn main:app --host 127.0.0.1 --port 8000

# Terminal 2 - Start Frontend
cd frontend
streamlit run app.py
```

---

## 🍎 macOS Setup

### 1. Install Python
```bash
# Using Homebrew
brew install python@3.11

# Or download from https://python.org/downloads/
```

### 2. Install MongoDB
```bash
# Using Homebrew
brew tap mongodb/brew
brew install mongodb-community

# Start MongoDB
brew services start mongodb-community
```

### 3. Clone and Setup Project
```bash
# Clone the repository
git clone <repository-url>
cd ai_fitness_tracker

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 4. Run the Application
```bash
# Terminal 1 - Start Backend
cd backend
python -m uvicorn main:app --host 127.0.0.1 --port 8000

# Terminal 2 - Start Frontend
cd frontend
streamlit run app.py
```

---

## 🐳 Docker Setup (Cross-Platform)

### 1. Install Docker
- **Windows**: Download Docker Desktop from https://docker.com
- **Linux**: `sudo apt install docker.io docker-compose`
- **macOS**: Download Docker Desktop from https://docker.com

### 2. Create Dockerfile
```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libgl1-mesa-glx \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose ports
EXPOSE 8000 8501

# Start command
CMD ["bash", "-c", "cd backend && uvicorn main:app --host 0.0.0.0 --port 8000 & cd ../frontend && streamlit run app.py --server.port 8501 --server.address 0.0.0.0"]
```

### 3. Create docker-compose.yml
```yaml
version: '3.8'
services:
  mongodb:
    image: mongo:7.0
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db

  fitness-tracker:
    build: .
    ports:
      - "8000:8000"
      - "8501:8501"
    depends_on:
      - mongodb
    environment:
      - MONGODB_URL=mongodb://mongodb:27017
    volumes:
      - .:/app

volumes:
  mongodb_data:
```

### 4. Run with Docker
```bash
# Build and run
docker-compose up --build

# Or run individual services
docker-compose up mongodb
docker-compose up fitness-tracker
```

---

## ☁️ Cloud Deployment Options

### 1. **Heroku**
```bash
# Install Heroku CLI
# Windows: Download from https://devcenter.heroku.com/articles/heroku-cli
# Linux/macOS: curl https://cli-assets.heroku.com/install.sh | sh

# Login to Heroku
heroku login

# Create Heroku app
heroku create your-fitness-tracker

# Add MongoDB addon
heroku addons:create mongolab

# Deploy
git push heroku main
```

### 2. **Railway**
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Deploy
railway up
```

### 3. **Render**
- Connect your GitHub repository
- Set build command: `pip install -r requirements.txt`
- Set start command: `cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT`

---

## 🔧 Environment Configuration

### Create .env file
```env
# Database
MONGODB_URL=mongodb://localhost:27017
DATABASE_NAME=fitness_tracker

# Security
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# For cloud deployment, use environment variables
# MONGODB_URL=mongodb+srv://username:password@cluster.mongodb.net
```

---

## 🚀 Quick Start Scripts

### Windows (PowerShell)
```powershell
# quick_start.ps1
Write-Host "Starting AI Fitness Tracker..."

# Activate virtual environment
.\venv\Scripts\Activate.ps1

# Start MongoDB (if not running as service)
Start-Process mongod

# Start Backend
Start-Process powershell -ArgumentList "-Command", "cd backend; python -m uvicorn main:app --host 127.0.0.1 --port 8000"

# Start Frontend
Start-Process powershell -ArgumentList "-Command", "cd frontend; streamlit run app.py"

Write-Host "Application started! Access at http://localhost:8501"
```

### Linux/macOS (Bash)
```bash
#!/bin/bash
# quick_start.sh

echo "Starting AI Fitness Tracker..."

# Activate virtual environment
source venv/bin/activate

# Start MongoDB (if not running as service)
sudo systemctl start mongod

# Start Backend
cd backend && python -m uvicorn main:app --host 127.0.0.1 --port 8000 &

# Start Frontend
cd ../frontend && streamlit run app.py &

echo "Application started! Access at http://localhost:8501"
```

---

## 🐛 Troubleshooting

### Common Issues

1. **MediaPipe DLL Error (Windows)**
   ```bash
   pip uninstall mediapipe
   pip install --user mediapipe==0.10.8
   ```

2. **MongoDB Connection Error**
   ```bash
   # Check if MongoDB is running
   sudo systemctl status mongod  # Linux
   net start MongoDB             # Windows
   brew services list           # macOS
   ```

3. **Port Already in Use**
   ```bash
   # Find and kill process using port 8000
   lsof -ti:8000 | xargs kill -9  # Linux/macOS
   netstat -ano | findstr :8000   # Windows
   ```

4. **Permission Denied (Linux/macOS)**
   ```bash
   chmod +x quick_start.sh
   sudo chown -R $USER:$USER .
   ```

---

## 📱 Access the Application

Once running, access the application at:
- **Frontend**: http://localhost:8501
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs

---

## 🔒 Security Notes

1. **Never commit .env files** with sensitive data
2. **Use strong passwords** for MongoDB in production
3. **Enable HTTPS** for production deployments
4. **Regularly update dependencies** for security patches

---

## 📞 Support

If you encounter issues:
1. Check the troubleshooting section above
2. Verify all prerequisites are installed
3. Check system logs for error messages
4. Ensure ports 8000 and 8501 are available 