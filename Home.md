# itecha

## 安装说明
安装前请确定安装了 Python 3，并能在 cmd、powershell 或 bash 中正常使用 pip3 命令。

下载 wheel 包：https://py.longern.com/itecha-0.1.0-py3-none-any.whl

使用 pip3 安装 wheel 包
```
pip3 install itecha-0.1.0-py3-none-any.whl
```

初始化数据库
```
itecha migrate
```

创建管理员账号
```
itecha createsuperuser
```

运行服务器
```
itecha runserver 0.0.0.0:17362
```