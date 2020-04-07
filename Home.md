# 如何使用
创建lor目录，拷贝以下文件夹到lor目录
```
bin
lib/lor
resty
spec
```
将`lor.bat` 和 `lor.lua` 拷贝到 `resty.bat` 同级目录下

## 创建项目
```
lor.bat new blog
```
## 启动项目
```
nginx -p blog/ -c conf/nginx-dev.conf
```
访问 [localhost:8888](http://localhost:8888)
# 说明
目前仅创建项目可用