<p align="center">
  <!-- 后续上传鹿头 Logo 至 docs/logo.png 后自动生效 -->
  <img src="docs/logo.png" alt="Luck门店助手 Logo" width="110" />
</p>

<h1 align="center">Luck门店助手（LSA）</h1>

<p align="center">
  面向 RK3288 单屏机（Android 5.1.1）的常驻悬浮窗工具，覆盖物料秒级效期倒计时、茶汤预制联动、90% 音量无限循环响铃与闭店提醒。
</p>

<p align="center">
  <img src="[https://img.shields.io/badge/version-v1.0.0-1D4ED8?style=flat-square](https://img.shields.io/badge/version-v1.0.0-1D4ED8?style=flat-square)" alt="Version" />
  <img src="[https://img.shields.io/badge/Android-5.1.1%2B%20(API%2021)-3DDC84?style=flat-square&logo=android&logoColor=white](https://img.shields.io/badge/Android-5.1.1%2B%20(API%2021)-3DDC84?style=flat-square&logo=android&logoColor=white)" alt="Android 5.1.1+" />
  <img src="[https://img.shields.io/badge/Target-RK3288%20单屏机-475569?style=flat-square](https://img.shields.io/badge/Target-RK3288%20单屏机-475569?style=flat-square)" alt="RK3288" />
  <img src="[https://img.shields.io/badge/License-MIT-0EA5E9?style=flat-square](https://img.shields.io/badge/License-MIT-0EA5E9?style=flat-square)" alt="License" />
</p>

<p align="center">
  <a href="#核心功能">核心功能</a> ·
  <a href="#界面预览">界面预览</a> ·
  <a href="#环境要求">环境要求</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#更新日志">更新日志</a>
</p>

---

## 核心功能

### 1. 常驻悬浮球与分级视觉提醒
- **常驻不缩边**：悬浮球常驻系统最上层，支持自由拖动、单击展开或收起主面板；收起后 WebView 保持后台运行，不影响计时与响铃。
- **状态直显**：
  - 空闲状态：深蓝色，显示 `效期`。
  - 泡茶中：亮蓝色，实时显示最快到期茶汤的 `MM:SS` 倒计时。
  - 效期临期（剩余 ≤ 15 分钟）：橙黄色，显示 `临期`。
  - 茶泡好 / 物料已过期：原生轻量动画触发**红光高频闪烁 + 缩放跳动**，显示 `泡好!` 或 `报废!`。

### 2. 效期倒计时与防过期扫码
- **秒级实时跳动**：所有物料卡片显示 `HH:MM:SS` 倒计时、剩余进度条及具体到期时间（`HH:MM`），临期提醒固定为提前 15 分钟。
- **默认预设与自定义**：内置 `珍珠（4h）`、`木薯（6h）` 快捷按钮，支持手动添加自定义物料（小时 + 分钟）。
- **防过期扫码提示**：剩余时间 ≤ 5 分钟或已过期时，卡片高亮显示 **`单屏机报损 · 严禁过期扫码`**。
- **误删 5 秒撤销**：点击删除卡片后，底部弹出 5 秒撤销条，防止高峰期误触。

### 3. 茶汤预制联动与 14 分钟红线提醒
- **泡制同步记效期**：内置 `茉莉（泡制 8 分钟 / 同步 4h 效期）`、`红茶（泡制 12 分钟 / 同步 4h 效期）` 及自定义茶汤；点击开始泡制瞬间，自动将对应茶汤写入效期倒计时列表。
- **超时正计时**：泡制倒计时归零后自动转为**红色超时正计时**（如 `已超时 +01:25`），辅助守住 14 分钟未捞茶包红线。

### 4. 90% 音量无限循环铃声
- **内置 3 段本地铃声**：默认清脆木琴、温暖拇指琴、清透风铃琴，支持在面板内试听与持久化切换。
- **真·单曲循环**：针对 Android 5.1.1 做了播放完成重播兜底，不点击「完成 / 停止响铃」持续循环播放。
- **自动拉高与恢复音量**：触发响铃时自动将系统媒体音量调至最大值的 **90%**，停止响铃后自动恢复为原始音量。

### 5. 免打包编辑、开机自启与闭店模式
- **快捷按钮自由编辑**：面板内可直接增删改底部物料与茶汤按钮的名称和默认时长，支持一键恢复默认，门店换季上新无需重新编译 APK。
- **开机自启动**：监听系统开机广播，单屏机重启后自动拉起悬浮球。
- **闭店专属界面（可选开关）**：支持设置每日闭店时间（如 `20:00`），且**每日 18:00 之前绝不触发**；到点后停止全部计时并切入闭店界面，可通过「全部预制物料已报废」二次确认或重启设备恢复正常界面。

---

## 界面预览

> `[待补充]` 建议在 `docs/` 目录放入实拍或录屏截图（推荐 PNG 格式、宽度 360–420px）：
> - `docs/preview-expiry.png`（效期倒计时主界面）
> - `docs/preview-brew.png`（茶汤预制与超时正计时界面）
> - `docs/preview-closing.png`（闭店专属界面）

---

## 环境要求

| 项目 | 规格 |
| :--- | :--- |
| **最低系统版本** | Android 5.0（`minSdk 21`），重点适配 Android 5.1.1（API 22） |
| **目标适配硬件** | RK3288 门店单屏机（同时兼容常规 Android 手机） |
| **签名与前端兼容** | V1 + V2 双签名；内嵌网页采用纯 ES5 + Flex 布局 |
| **所需系统权限** | 悬浮窗权限（`SYSTEM_ALERT_WINDOW`）、开机自启（`RECEIVE_BOOT_COMPLETED`） |

---

## 下载与安装

### 获取安装包
- **方式一（推荐）**：前往本仓库右侧 [Releases](https://github.com/Linxyovo/luck-store-assistant/releases) 页面下载最新版本的 APK。
- **方式二（云端构建产物）**：前往顶部 [Actions](https://github.com/Linxyovo/luck-store-assistant/actions) 页面，点开最新一次绿勾的 `Build Android APK` 记录，在底部 **Artifacts** 下载并解压。

### 安装到 RK3288 单屏机
> Android 5.1.1 自带浏览器缺少现代 HTTPS 证书，无法直接访问多数网盘或网页版微信，建议使用以下方式传输：

1. **U 盘拷贝（推荐）**：将 APK 拷入 U 盘插入单屏机 USB 口，打开单屏机自带的「资源管理器 / 文件管理」找到 APK 点击安装。
2. **局域网 HTTP 传输**：手机与单屏机连接同一 Wi-Fi，使用支持局域网共享的 App 开启本地 `http://` 服务，在单屏机浏览器输入局域网 IP 下载后从文件管理器安装。
3. **首次启动**：点击桌面 **Luck门店助手** 图标；Android 6.0+ 设备按提示开启「显示在其他应用上层」权限即可（Android 5.1.1 默认直接弹出悬浮球）。

---

## 常见问题

- **单屏机提示「解析包时出现问题」**：请确认安装的是 `v1.0.0` 及以上版本（开启了 V1+V2 双签名且 `minSdk 21`），不要误装早期 `minSdk 23` 测试包。
- **单屏机浏览器下载列表点不开 APK**：这是 Android 5.1.1 浏览器通病，直接改从系统自带的「文件管理 / 资源管理器」进入 `Download` 文件夹点击安装即可。
- **点击响铃没有声音**：请确认单屏机未处于物理静音状态，且扬声器正常；应用在触发正式提醒时会自动将媒体音量拉至 90%。

---

## 更新日志

完整版本记录请查看 [Releases](https://github.com/Linxyovo/luck-store-assistant/releases)。

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
