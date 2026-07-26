# 5.1 Windows目录关联


## 链接
- [删除TrustedInstaller权限的目录](#del_dir)


<a id="del_dir"></a>
### 删除TrustedInstaller权限的目录：

##第一步：取得所有权
例如：
```
	takeown /f "E:\win10pe_amd64" /r /d y
```
参数：
- /f 指定目录
- /r 递归
- /d y 自动回答 Yes


##第二步：赋予 Administrators 完全控制权限
例如：
```
	icacls "E:\win10pe_amd64" /grant Administrators:F /t /c
```
参数：
- /t 递归
- /c 出错继续

## 链接

- [目录](directory.md)
- 上一部分：[vc编译错误](vc_compile_err.md)
- 下一节: [XXXX](xxx.md)
