# 下载代码

由于 Explosion 采用 SubModule 的方法管理部分第三方库，所以下载代码时需要使用如下指令：

```shell
git clone --recursive https://github.com/ExplosionEngine/Explosion.git
```

# 平台与编译器支持

| 平台 | 编译器 | 支持情况 |
| - | - | - |
| Windows | Visual Studio 2019 | ✅ |
| Windows | MinGW | ✅ |
| MacOS | CLang | ✅ |
| Linux | GCC | ✅ |

# 依赖安装

目前未源码编译的第三方库只有 VulkanSDK，需要自行去 [LunarX Vulkan SDK](https://vulkan.lunarg.com/sdk/home) 下载，各个平台的安装方法各不相同，这里不再赘述，安装完成后配置环境变量即可：

```shell
VULKAN_SDK=${your_vulkan_path}
```

其他的第三方库都会即时编译，不需要额外配置。

# 命令行构建

使用 CMake 生成工程文件：

```shell
mkdir build
cd build
cmake ..
```

启动构建：

```shell
cmake --build .
```

# IDE 支持

推荐使用 [CLion](https://www.jetbrains.com/clion/) 进行开发，配置好 ToolChain 后只需要打开项目根路径即可开始开发，配置将全自动完成。

如果你想在 Windows 平台上使用 Visual Studio 进行开发也可以，只需要在 CMake 生成工程时修改命令：

```shell
mkdir build
cd build
cmake .. -G "Visual Studio 16 2019"
```

完成后在 build 目录下会生成 Visual Studio 的解决方案文件，打开解决方案即可。