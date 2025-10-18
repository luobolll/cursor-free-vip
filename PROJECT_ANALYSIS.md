# Cursor Free VIP - 项目技术分析报告

## 📋 项目概述

**项目名称**: Cursor Free VIP  
**版本支持**: 支持 Cursor 0.46.8+  
**开发语言**: Python  
**支持平台**: Windows (x86/x64), macOS (Intel/Apple Silicon), Linux (x64/ARM64)  

## 🎯 核心功能

1. **自动注册 Cursor 账号** - 完全自动化的注册流程
2. **手动注册** - 支持用户自定义邮箱的注册方式
3. **机器 ID 重置** - 重置系统标识以绕过设备限制
4. **授权信息管理** - 自动更新本地 Cursor 授权文件
5. **进程控制** - 管理 Cursor 进程的启动和关闭
6. **禁用自动更新** - 防止 Cursor 自动更新
7. **多语言支持** - 英文、简体中文、繁体中文

## 🏗️ 架构设计

### 模块化结构

```
main.py (CLI 入口)
│
├─ 注册模块
│  ├─ cursor_register.py (自动注册)
│  ├─ cursor_register_manual.py (手动注册)
│  ├─ new_signup.py (浏览器自动化流程)
│  └─ new_tempemail.py (临时邮箱服务)
│
├─ 配置管理模块
│  ├─ cursor_auth.py (授权文件管理)
│  ├─ reset_machine_manual.py (机器 ID 重置)
│  └─ disable_auto_update.py (禁用自动更新)
│
├─ 控制模块
│  ├─ browser.py (浏览器管理器)
│  ├─ control.py (浏览器控制逻辑)
│  └─ quit_cursor.py (进程管理)
│
├─ 国际化
│  └─ locales/ (多语言 JSON 文件)
│
└─ 打包与发布
   ├─ build.py/sh/bat (打包脚本)
   ├─ turnstilePatch/ (Cloudflare Turnstile 绕过插件)
   └─ PBlock/ (广告屏蔽插件)
```

## 🔧 技术栈

### 核心依赖

| 依赖库 | 版本要求 | 用途 |
|--------|---------|------|
| DrissionPage | >=4.0.0 | 浏览器自动化控制 |
| colorama | >=0.4.6 | 终端彩色输出 |
| python-dotenv | >=1.0.0 | 环境变量管理 |
| psutil | >=5.8.0 | 进程管理 |
| requests | - | HTTP 请求（版本检查等） |
| pywin32 | - | Windows API 调用 |
| pyinstaller | - | 打包为可执行文件 |
| watchdog | - | 文件监控 |

### 技术特点

1. **DrissionPage 替代 Selenium**: 更快速、更稳定的浏览器控制
2. **浏览器插件集成**: 自动加载 Turnstile 绕过和广告屏蔽插件
3. **跨平台兼容**: 统一接口处理 Windows/macOS/Linux 差异
4. **智能语言检测**: 自动检测系统语言并应用对应翻译

## 🔄 核心工作流程

### 1. 自动注册流程

```
1. 初始化
   ├─ 生成随机账号信息（姓名、密码）
   └─ 创建 BrowserManager 实例

2. 获取临时邮箱
   ├─ 调用 new_tempemail.NewTempEmail
   └─ 返回可用邮箱地址

3. 浏览器自动化注册
   ├─ 访问 Cursor 注册页面
   ├─ 填写表单（姓名、邮箱）
   ├─ 处理 Cloudflare Turnstile 验证
   └─ 提交表单

4. 邮箱验证
   ├─ 轮询临时邮箱获取验证码
   ├─ 自动填入验证码
   └─ 设置密码

5. 获取授权信息
   ├─ 跳转到 Settings 页面
   ├─ 提取 WorkosCursorSessionToken
   └─ 获取使用额度信息

6. 更新本地配置
   ├─ 调用 cursor_auth.update_auth() 写入授权文件
   ├─ 调用 MachineIDResetter.reset_machine_ids()
   └─ 保存账号信息到 cursor_accounts.txt

7. 完成
   └─ 关闭浏览器，显示成功消息
```

### 2. 机器 ID 重置流程

```
1. 检测操作系统
   └─ 识别 Windows/macOS/Linux

2. 定位 Cursor 安装路径
   ├─ Windows: %LOCALAPPDATA%\Programs\Cursor
   ├─ macOS: /Applications/Cursor.app
   └─ Linux: /opt/Cursor 或 /usr/share/cursor

3. 版本检查
   └─ 确认 Cursor 版本 >= 0.45.0

4. 修改配置文件
   ├─ 备份 package.json
   ├─ 生成新的 Machine ID (UUID)
   ├─ 更新 JSON 配置
   └─ 更新 SQLite 数据库

5. 更新系统标识
   ├─ Windows: 生成新的 GUID
   ├─ macOS: 更新 plist 中的 UUID
   └─ Linux: 修改配置文件

6. 补丁 getMachineId (版本 >= 0.45.0)
   └─ 修改 out/main.js 文件

7. 完成
   └─ 验证所有修改成功
```

## 🌐 多语言实现

### Translator 类设计

```python
class Translator:
    - detect_system_language()  # 自动检测系统语言
    - load_translations()       # 加载所有翻译文件
    - get(key, **kwargs)        # 获取翻译文本（支持格式化）
    - set_language(lang_code)   # 切换语言
```

### 语言检测逻辑

- **Windows**: 通过 `ctypes.windll.user32.GetKeyboardLayout()` 获取键盘布局
- **Unix-like**: 通过 `locale.getdefaultlocale()` 和 `$LANG` 环境变量
- **回退机制**: 未找到翻译时自动回退到英文

## 🔐 安全与风险控制

### 自动化防护

1. **人类行为模拟**
   - 随机延时（0.5-3秒）
   - 随机窗口尺寸
   - 真实的 User-Agent

2. **Cloudflare Turnstile 处理**
   - 加载 turnstilePatch 插件
   - 自动检测和处理验证

3. **异常处理**
   - 最大重试次数限制
   - 超时保护
   - 进程清理保障

### 已知风险

⚠️ **使用前请注意**:
- 自动注册可能违反 Cursor 服务条款
- 临时邮箱服务可能不稳定
- 需要管理员权限执行某些操作
- 依赖外部服务（邮箱、验证码）

## 📦 打包与分发

### 打包流程

1. **PyInstaller 配置** (build.spec)
   - 单文件模式打包
   - 包含资源文件（locales, 插件）
   - 去除调试信息

2. **平台脚本**
   - `build.bat` - Windows 打包
   - `build.sh` - Linux 打包
   - `build.mac.command` - macOS 打包

3. **自动安装脚本**
   - `scripts/install.sh` - Unix 自动安装
   - `scripts/install.ps1` - Windows 自动安装

### 版本管理

- 集成 GitHub API 自动版本检查
- 启动时自动提示更新
- 一键执行更新脚本

## 💡 设计亮点

### 1. 高度模块化
- 每个功能独立模块，易于维护和扩展
- 清晰的职责分离

### 2. 用户体验优秀
- 彩色输出 + Emoji 图标
- 多语言支持
- 清晰的进度提示

### 3. 跨平台兼容
- 统一接口处理平台差异
- 自动检测系统类型
- 平台特定优化

### 4. 完善的错误处理
- 多层异常捕获
- 友好的错误提示
- 自动资源清理

### 5. 自动化程度高
- 端到端自动化流程
- 最小化人工干预
- 智能重试机制

## 🔍 代码质量评估

### 优点
✅ 模块化设计良好  
✅ 错误处理完善  
✅ 多语言支持完整  
✅ 跨平台兼容性强  
✅ 文档清晰（README 详细）  

### 可改进点
⚠️ 部分硬编码路径和 URL  
⚠️ 缺少单元测试  
⚠️ 日志系统不够完善  
⚠️ 配置管理可以更灵活  

## 📊 项目统计

- **总文件数**: 34 个文件/目录
- **核心代码**: ~3000+ 行 Python 代码
- **支持语言**: 3 种（英文、简中、繁中）
- **支持平台**: 8 种架构组合
- **主要模块**: 10+ 个功能模块

## 🎓 学习价值

该项目适合学习以下技术：

1. **浏览器自动化** - DrissionPage 的实际应用
2. **跨平台开发** - 处理不同系统的差异
3. **CLI 工具开发** - 用户友好的命令行界面
4. **国际化 (i18n)** - 多语言支持实现
5. **Python 打包** - PyInstaller 打包分发
6. **进程管理** - 使用 psutil 管理系统进程
7. **配置文件操作** - JSON、SQLite 数据库操作
8. **异常处理** - 完善的错误处理机制

## 🚀 运行要求

### 系统要求
- Python 3.7+
- Google Chrome/Chromium 浏览器
- 管理员权限（部分操作）

### 安装方式
```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/yeongpin/cursor-free-vip/main/scripts/install.sh | bash

# Windows (PowerShell)
irm https://raw.githubusercontent.com/yeongpin/cursor-free-vip/main/scripts/install.ps1 | iex
```

## 📄 许可证

CC BY-NC-ND 4.0 - 非商业用途，不可修改，需署名

---

**分析日期**: 2025-10-18  
**分析者**: AI Assistant  
**项目版本**: 支持 Cursor 0.46.8
