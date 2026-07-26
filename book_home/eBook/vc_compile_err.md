# 4.1.1 vc编译错误

## 链接
- [error C2471](#C2471)
- [error C2872](#C2872)
- [error C2873](#C2873)

<a id="C2471"></a>
## error C2471
### error C2471: cannot update program database vc90.pdb
从VC6直接跳到VS2008
这个vs2008一个著名的bug。详情可以参见https://connect.microsoft.com/VisualStudio/feedback/ViewFeedback.aspx?FeedbackID=309462
官方现有解决方案如下：

```
       I have found an alternate way for the time beging to avoid C2471 error but it works only in the case of successful release build.
      for this click Build menu than Configuration manager than create a new setting from release settings. Change following things in your project settings as :
C\C++ | General | Debug Information format | C7 Compatible (/Z7)
C\C++ | Code Generation | Enable String Pooling | Yes (/GF)
Linker |Debuging |General Debug Info | Yes (/DEBUG)
        after these settings. Rebuild your application. 
	I''m sure you will be able to resolve the pdb updation issue if it is really not hampering your other settings. 
	Hope it will be helpful to you.
```


<a id="C2872"></a>
## error C2872
### error C2872: “byte”: 不明确的符号

这是 C++17 引入的 std::byte 与 Windows SDK 中定义的全局 byte 冲突 导致的经典问题。
而 C++17 的 <cstddef> 中又定义了：

```C++
	namespace std {
	    enum class byte : unsigned char {};
	}
```

根据编译时候的头文件包含关系，调查出错的头文件之前是不是包含了cstddef头文件。
比如对于在下面例子中编译错误
```
	...
	1>LuaDll.cpp
	1>C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\um\objidlbase.h(2182,79): error C2872: “byte”: 不明确的符号
	1>C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\shared\rpcndr.h(191,23): message : 可能是“unsigned char byte”
	1>D:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.29.30133\include\cstddef(28,12): message : 或    “std::byte”
	...
```

编译属性中添加/showIncludes

```
项目属性
  C/C++
    Advanced(高级)
      Show Includes(显示包含文件)
        Yes (/showIncludes)
```

编译结果如下(没关系的log省略)

```
	1>LuaDll.cpp
	1>注意: 包含文件:  D:\git\dell2wyse5070\RegEditor_static\RegEditor_dev\tools\spawner\LuaDll.h
	1>注意: 包含文件:  D:\git\dell2wyse5070\RegEditor_static\RegEditor_dev\RegEditor\log\ComLog.h
	1>注意: 包含文件:   D:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.29.30133\include\vector
	1>注意: 包含文件:    D:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.29.30133\include\xmemory
	1>注意: 包含文件:     D:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.29.30133\include\limits
	1>注意: 包含文件:      D:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.29.30133\include\xstddef
	1>注意: 包含文件:       D:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.29.30133\include\cstddef
	1>注意: 包含文件:  D:\git\dell2wyse5070\RegEditor_static\RegEditor_dev\tools\spawner\js\CWSH.h
	1>注意: 包含文件:   C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\um\ActivScp.h
	1>注意: 包含文件:    C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\um\ole2.h
	1>注意: 包含文件:     C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\um\objbase.h
	1>注意: 包含文件:      C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\um\combaseapi.h
	1>注意: 包含文件:       C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\um\objidlbase.h
	1>C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\um\objidlbase.h(2182,79): error C2872: “byte”: 不明确的符号
	1>C:\Program Files (x86)\Windows Kits\10\Include\10.0.19041.0\shared\rpcndr.h(191,23): message : 可能是“unsigned char byte”
	1>D:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.29.30133\include\cstddef(28,12): message : 或    “std::byte”
```

上面例子中，编译错误的原因是包含"ComLog.h"头文件位置在包含"CWSH.h"头文件的位置前面。

<a id="C2873"></a>
## error C2873

## 链接
- [error C2471](#C2471)
- [error C2872](#C2872)
- [error C2873](#C2873)

- [目录](directory.md)
- 上一部分：[qemu+kvm](3.1_qemu_kvm.md)
- 下一部分: [Windows目录](windows_dir.md)
