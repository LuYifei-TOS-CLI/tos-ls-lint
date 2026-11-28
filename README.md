# ls-lint for TerraMaster TOS

在终端运行 ls-lint，按配置中的命名规则检查文件和目录。上游开发者为 Lucas Löffel，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-ls-lint/releases)

```sh
ls-lint
```

在目标目录中创建 .ls-lint.yml 定义命名规则。工具会报告违规路径。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/loeffel-io/ls-lint/releases/tag/v2.3.2) · [对应版本源码](https://github.com/loeffel-io/ls-lint/tree/v2.3.2)
