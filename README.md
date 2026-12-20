# download_NOAA_ISD_data

<!-- local-audit:2026-12-20:start -->

## 仓库说明与审计记录

### 用途

历史 NOAA ISD/ISD-Lite 目录枚举、并行下载与归档解包脚本。

### 主要入口

- `run.py`、`download_noaa_ftp.py`、`download_noaa_ftp_isd_lite.py`、`unzip.sh`。
- 需要可访问的数据端点、按年份配置的目标目录和用于解压的 Shell 工具；各 Python 脚本用途不同。

### 已核对的范围

- 基准提交：`74bf2b1797e4`。Python 3.12 语法 3 个文件；Pyflakes 3 个文件；Shell 语法 3 个文件；ShellCheck 3 个文件。
- 执行的是只读静态检查，不是集成测试；未执行此仓库的脚本、联网下载或科研计算。

### 发现与限制

- 在上述覆盖范围内，未确认新的失败项；不等于代码可运行或算法正确。

**依赖或待复核**
- `download_noaa_ftp.py:56`：该文件的工作线程下载命令被注释，入口只走目录枚举；不能把它当成正在下载的脚本。

### 建议的下一步

先确认服务地址及方向，只下载一站一年，核验文件大小和记录时间。不要假设每个入口都会执行下载。

<!-- local-audit:2026-12-20:end -->
