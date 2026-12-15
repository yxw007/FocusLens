**简体中文** | [English](README.md)

# FocusLens

自动跟随放大的 macOS 屏幕录制工具：录屏时自动放大鼠标操作区域，配合合成光标、裁剪、逐段变速，导出 MP4 / GIF。

> 本仓库只发布**官方构建**与版本说明，不包含源码。
> 源码维护在私有仓库，安装包由 CI 自动构建后发布到这里。

## 下载

**[⬇️ 下载最新版](https://github.com/yxw007/FocusLens/releases/latest)**

| 文件 | 用途 |
| --- | --- |
| `FocusLens-<version>-arm64.dmg` | 安装包（推荐） |
| `FocusLens-<version>-arm64.zip` | 解压得到 App，供后续自动更新使用 |
| `latest.json` | 版本清单（客户端升级用） |

系统要求：**macOS 14+，Apple Silicon（arm64）**。暂不支持 Intel 机型与 Windows。

## 安装

1. 下载 `FocusLens-<version>-arm64.dmg`。
2. 打开 dmg，把 **FocusLens** 拖进「应用程序」。
3. 首次启动如果提示「无法验证开发者」：
   - **macOS 15 及以上**：打开「系统设置 → 隐私与安全性」，在页面底部点「仍要打开」；
   - **macOS 14**：按住 Control 点击 App 图标，选择「打开」。
4. 首次录制前，在「系统设置 → 隐私与安全性 → **屏幕录制**」中勾选 FocusLens，然后重启应用。

> 当前构建使用 ad-hoc 签名、未做 Apple 公证，所以首次启动需要上面这一步手动放行。
> 每次升级后系统可能重新询问屏幕录制权限，属于同一原因。

## 功能

- 全屏 / 自定义区域 / 窗口三种录制方式，桌面悬浮工具条与倒计时
- 自动鼠标跟随放大，点击聚类生成可编辑缩放区间，也可手动取景
- 编辑器支持 trim、split、ripple 删除、按片段 0.25–4× 变速、撤销 / 重做
- 居中裁剪：Original / 16:9 / 9:16 / 1:1，实时预览
- 导出 MP4 / GIF，可选 4K / 1440p / 1080p / 720p / 480p 与 10–60fps
- 录制库：搜索、重命名、多选删除、定位文件
- `.focuslens` 工程文件关联，双击即可回到编辑器
- 简体中文 / English，跟随系统语言

## 版本说明

每个 Release 的正文包含该版本的变更与安装说明；
机器可读的版本信息见 `latest.json`。

## 许可

专有软件，版权归 FocusLens 所有。详见 [LICENSE](LICENSE)。
