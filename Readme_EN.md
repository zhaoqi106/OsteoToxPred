# Flask Application Deployment Guide

## 🔧 Environment Setup

1. Install dependencies
```bash
pip install --upgrade pip && pip install torch==2.5.0+cpu  --index-url https://download.pytorch.org/whl/cpu && pip install torch-geometric torch-scatter torch-sparse -f https://data.pyg.org/whl/torch-2.5.0+cpu.html && pip install -r requirements.txt
```

2. Start the application
```bash
python app.py
```


## 📁 Directory Structure
```
FlaskProject/
├── app.py                 # Main application file
├── config_production.py   # Production configuration
├── requirements.txt       # Dependencies list
├── run_production.py      # Production startup script
├── Dockerfile             # Docker configuration
├── models/                # Model-related files
├── static/                # Static assets
├── templates/             # Jinja2 templates
├── data/                  # Data files
└── ckpt/                  # Model checkpoints
```

## 📊 Performance Optimization

1. Workers: Default 4 worker processes; adjust based on server resources
2. Timeout: Request timeout is 120 seconds, suitable for long-running predictions


## 🔒 Security Recommendations

1. Limit file uploads: set a 16MB file size limit
2. Session management: use filesystem-based sessions to avoid Redis dependency


