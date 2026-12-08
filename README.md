# Java Pilot

面向 Windows 10/11 x64 的 Java 自动下载、便携安装与环境管理工具。它会扫描本机 Java、匹配 Minecraft 所需版本，并安全地管理 `JAVA_HOME` 与 `PATH`。

> 需要自动下载和安装 Minecraft 服务端？请使用 [Minecraft Server Pilot](https://github.com/RatscOvO/minecraft-server-pilot)。

## 功能



- 在每个 Java 选项前显示推荐的 Minecraft 版本范围。
- 启动后通过 Mojang 正式版元数据在线校准最新 Minecraft 所需 Java；离线时使用本地缓存和内置表，未来出现新 Java 主版本时自动增加选项。
- 支持 Java 6、7、8、11、16、17、21、25；Java 6/7 会显示停止安全维护警告。
- Eclipse Temurin、Azul Zulu、BellSoft Liberica、Amazon Corretto 自动解析与跨供应商回退。
- 使用柔和的雾蓝浅色主题，日志控制台单独保留低眩光深色，主界面与 Java 管理器保持一致。
- 自动显示命令行实际调用的 PATH Java 与当前 `JAVA_HOME`；真实启动验证版本和位数，两者冲突或配置损坏时直接给出说明。
- 切换默认 Java 时会把目标 `bin` 写成用户 PATH 的明确首项并验证当前命令行；若系统 PATH 抢占优先级，可由用户确认 UAC 后把目标放到系统 PATH 首位。旧 Java 与其他 PATH 条目不会删除，修改前会保存完整备份。
- Java 管理器右上角显示环境备份数量，可在二次确认与 UAC 授权后清除全部 Java Pilot 环境备份；只删除备份目录顶层的 `environment-*.json`，不会修改 Java、`JAVA_HOME`、PATH 或其他文件。
- 默认 Java 的启动验证、环境写入和管理器操作采用全异步调用，不在 WPF 界面线程同步等待；操作期间禁用重复点击，并保留超时、取消和完整异常报告。
- 自动扫描 `JAVA_HOME`、PATH、注册表、常见厂商目录与 Java Pilot 目录，只复用通过真实启动验证的 64 位同主版本 Java。
- 使用 ZIP 便携安装，不调用 MSI，不需要管理员权限或点击安装向导。
- 18 秒无数据自动保留断点并重连；连续 30 秒低于 24 KB/s 自动换线，避免“有一点速度但永远下不完”。
- 支持哈希/大小校验、解压前后双重版本验证和原子部署。
- 可选设置当前用户 `JAVA_HOME` 与用户 `PATH`，不会修改系统级环境变量。
- 环境变量写入后执行回读校验，被组策略或安全软件拦截时不会误报成功。
- 取消安装时保留下载断点，临时解压目录会被安全清理。
- 记住上次选择的版本、目录和安装选项；可强制更新到最新补丁或覆盖修复受损的便携 Java。
- 管理 Java Pilot 安装的多个运行时：重新验证、设为当前用户默认、打开目录和带标记校验的安全卸载。
- 全机 Java 库存会合并 `JAVA_HOME`、PATH、注册表、嵌套 JRE 和厂商目录中的重复入口，并同时显示 32/64 位。
- Windows 已注册的外部 Java 通过其 MSI/厂商正式卸载入口处理；来源无法确认的系统目录不会获得删除权限。
- 用户目录中的独立便携 Java 可在严格目录验证后二次确认移入回收站；外部 Java 也可先复制并纳入 Java Pilot 管理，原安装保持不变。
- 支持导入用户已有的 Windows x64 JDK ZIP；导入时仍执行版本、位数、启动和部署后复核，不会信任文件名。
- 只覆盖带有 Java Pilot 管理标记的 `jdk-*` 目录，绝不覆盖碰巧同名的普通文件夹。

## 构建与测试

```powershell
dotnet run --project .\tests\JavaPilot.SmokeTests\JavaPilot.SmokeTests.csproj -c Release
dotnet run --project .\tests\JavaPilot.SmokeTests\JavaPilot.SmokeTests.csproj -c Release -- --network
dotnet publish .\src\JavaPilot\JavaPilot.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o .\dist\win-x64
```

最终用户只需运行 `dist\java-pilot-win-x64\JavaPilot.exe`。PDB 仅用于开发者调试，不需要分发。

## 项目结构

- `src/JavaPilot`：WPF 桌面应用、Java 发现/下载/安装与环境管理服务。
- `tests/JavaPilot.SmokeTests`：Java 版本映射、版本解析和在线供应商元数据测试。
- `tests/FakeJavaShim`：测试用假 Java 程序。

## 相关项目

- [Minecraft Server Pilot](https://github.com/RatscOvO/minecraft-server-pilot)：Minecraft Java 版服务端自动下载、安装、验证与管理工具。
