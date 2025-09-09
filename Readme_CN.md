# Flask应用部署指南

## 🔧 环境配置

1. **创建环境**

```bash\
conda create -n osteotoxpred python=3.10 -y
conda activate osteotoxpred
```
2. **安装依赖**
```bash\
pip install --upgrade pip && pip install torch==2.5.0+cpu  --index-url https://download.pytorch.org/whl/cpu && pip install torch-geometric torch-scatter torch-sparse -f https://data.pyg.org/whl/torch-2.5.0+cpu.html && pip install -r requirements.txt
```

3. **启动应用**
```bash
# 默认 127.0.0.1:5000 且非调试
python app.py

# 自定义端口与调试
$env:HOST = "0.0.0.0"; $env:PORT = "8080"; $env:DEBUG = "1"; python app.py
```



## 📁 目录结构
```
FlaskProject/
├── app.py                 # 主应用文件
├── config_production.py   # 生产环境配置
├── requirements.txt       # 依赖包列表
├── run_production.py     # 生产环境启动脚本
├── Dockerfile            # Docker配置文件
├── models/               # 模型相关文件
├── static/               # 静态文件
├── templates/            # 模板文件
├── data/                 # 数据文件
└── ckpt/                # 模型检查点
```

## 📊 性能优化

1. **工作进程**: 默认4个工作进程，可根据服务器配置调整
2. **超时设置**: 请求超时120秒，适合长时间运行的模型预测


## 🔒 安全建议

1. **限制文件上传**: 已设置16MB文件大小限制
2. **Session管理**: 使用文件系统存储，避免Redis依赖

