# itecha

## Linux 安装说明
使用 pip3 安装 wheel 包
```
pip3 install dist/itecha-0.1.0-py3-none-any.whl
```

设置环境变量
```
export DJANGO_SETTINGS_MODULE=itecha.settings
```

初始化数据库
```
django-admin migrate
```

创建管理员账号
```
django-admin createsuperuser
```

运行服务器
```
django-admin runserver 0.0.0.0:17362
```