# py12306 环境快速启动

## 环境信息
- **Conda 环境名**: `py12306`
- **Python 版本**: 3.9
- **Conda 路径**: `D:\dev\conda`

## 激活环境
```bash
conda activate py12306
```

## 首次安装依赖
```bash
pip install -r requirements_fixed.txt
```

## 配置文件
- 当前配置: `env.py`
- 模板参考: `env.py.example`

## 启动
```bash
# 测试配置
python main.py -t

# 正式运行
python main.py
```

## Web 管理
http://127.0.0.1:8008  (admin / password)

## 注意事项
- 不要用 `requirements.txt`（有版本冲突），用 `requirements_fixed.txt`
- 该项目为 2019 年老项目，已修复多处兼容性问题（无限递归、API 格式变更等）
