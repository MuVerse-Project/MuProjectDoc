# 安装

## 下载

从 [GitHub Releases](https://github.com/MuVerse-Project/MK-ServerLauncher/releases) 下载，当前版本为 **VoidLand V0 Beta.1**：

- `MK-ServerLauncher.jar`：单文件 fat jar，已包含全部依赖（**推荐**）
- `MK-ServerLauncher-VoidLand_V0_Beta.1.zip`：application 发行包，`lib/` 下为分散的依赖 jar，附带 `bin/` 启动脚本，适合调试或单独替换依赖

## 运行要求

需要 Java 21 及以上版本。

## 使用

<tabs>
<tab title="Windows">
<procedure>
<step>解压下载的文件</step>
<step>在文件夹中执行 <code>java -jar MK-ServerLauncher.jar</code></step>
<step>首次启动会在应用目录生成 <code>MK-ServerLauncher.yml</code></step>
<step>通过浏览器访问 <code>http://127.0.0.1:20038</code> 进入网页界面</step>
<step>首次进入会要求设置访问令牌：登录页会展示一次性临时令牌，先输入它登录，再设置自己的令牌</step>
</procedure>
</tab>
<tab title="Linux">
<procedure>
<step>打开终端，通过 cd 命令进入解压后的文件夹中</step>
<step>执行 <code>java -jar MK-ServerLauncher.jar</code></step>
<step>通过浏览器访问 <code>http://127.0.0.1:20038</code> 进入网页界面</step>
</procedure>
</tab>
<tab title="Docker">
暂不可用
</tab>
</tabs>

## 配置

配置文件是应用目录下的 `MK-ServerLauncher.yml`，解析顺序：

`-Dmksl.home` → `MKSL_HOME` → 发行态 jar 目录 → 开发态工作目录

常用配置项：

| 键 | 说明 | 默认值 |
|---|---|---|
| `ServerFolder` | 服务器目录 | `servers` |
| `LogFolder` | 日志目录 | `logs` |
| `MuCorePort` | MuCore 端口 | `20040` |
| `MuViewPort` | MuView 端口 | `20038` |
| `MuViewAccessToken` | 整站访问令牌（留空 = 首次启动生成临时令牌） | 空 |
| `MuViewHost` | 监听地址，默认仅本机 | `127.0.0.1` |
| `MuViewCorsOrigins` | 跨域白名单，默认不放行 | 空 |
