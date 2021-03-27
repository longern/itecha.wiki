# itecha

## Linux 安装说明
使用 pip3 安装 wheel 包
```
pip3 install dist/itecha-0.1.0-py3-none-any.whl
```

初始化数据库
```
python3 -m itecha migrate
```

创建管理员账号
```
python3 -m itecha createsuperuser
```

运行服务器
```
python3 -m itecha runserver 0.0.0.0:17362
```