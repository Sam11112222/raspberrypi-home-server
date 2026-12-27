<div align="center">

# 🍓 Raspberry Pi Home Server + TV Box

### 一台树莓派 4B，同时是家庭服务器和 4K 电视盒子

![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%204B%208GB-c51a4a?style=for-the-badge&logo=raspberrypi&logoColor=white)
![OS](https://img.shields.io/badge/OS-Debian%2013%20(trixie)-a81d33?style=for-the-badge&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?style=for-the-badge&logo=docker&logoColor=white)
![Kodi](https://img.shields.io/badge/Kodi-21.3%20Omega-17b2e7?style=for-the-badge&logo=kodi&logoColor=white)

**Immich · Home Assistant · OpenList · Samba · 迅雷 · Kodi 电影墙 · RGB 风扇温控 · Cloudflare DDNS**

</div>

---

## ✨ 功能一览

| 服务 | 用途 | 访问方式 |
|---|---|---|
| 📸 **Immich** | 手机照片自动备份、AI 人脸/物体识别 | `:2283` |
| 🏠 **Home Assistant** | 智能家居中枢（HACS + 小米 Miot Auto） | `:8123` |
| ☁️ **OpenList** | 网盘聚合（123 网盘 / 本地 / 音乐） | `:5244` |
| 📁 **Samba** | 千兆局域网文件共享（提速配置） | `445` |
| ⚡ **网页版迅雷** | Docker 下载电影到电影硬盘 | `:2345`（仅局域网） |
| 🎬 **Kodi 21.3** | 中文电影墙、TMDB 刮削、硬件解码 | HDMI 输出 + `:8080` 遥控 |
| 🌀 **风扇控制** | 亚博 RGB 风扇温控 + 灯效网页 | `:8088` |
| 🌐 **DDNS 管理** | Cloudflare 动态域名同步、小黄云开关 | `:8088/ddns` |
| 📝 **自建 blog / chat** | Node.js Express | `:3000` / `:3100` |

## 🖥️ 硬件配置

- **Raspberry Pi 4B 8GB**，Raspberry Pi OS Lite / Debian 13
- 系统盘：128G USB 硬盘（Fanxiang S100Pro）
- 数据盘：2TB exFAT 硬盘（照片/文件）+ 160G NTFS 硬盘（电影盘 film）
- 亚博 RGB 风扇扩展板（I2C 0x0d）
- 双 HDMI 输出，固定 60Hz，CEC 电视遥控

## 📚 完整教程

### 1. 系统清理：删宝塔栈 + CasaOS
宝塔 Nginx/PHP/MySQL/Redis/FTP 与自建 Node 网站无关，全部删除；CasaOS 删除前先把 SMB 共享定义固化进 /etc/samba/smb.conf，硬盘加 fstab 自动挂载。
> ⚠️ 坑：宝塔加固给系统目录加了 immutable 属性，改文件报 Operation not permitted。解法：chattr -i 修改后 chattr +i 恢复。

### 2. Alist → OpenList 迁移（配置全保留）
停服务完整备份 → 在数据副本上转换用户角色格式（guest→1、admin→2、其余→0）→ 用户名/密码哈希/存储/设置不改 → 替换程序验证存储全部加载。

### 3. USB 硬盘自动挂载（拔盘不影响开机）
udev 规则 + 脚本 scripts/usb-automount.sh：插入自动挂到 /media/devmon/<设备>-<卷标>，跳过系统分区和 <512MB 小分区，脚本永远 exit 0，fstab 全部 nofail，挂载失败绝不拦开机。开机扫描服务补齐开机前已插的盘。

### 4. Samba 千兆提速
SMB2-3、关签名/加密、socket 缓冲 131072、sendfile、AIO 16384、strict locking=no。445 端口防火墙限制仅局域网。

### 5. RGB 风扇温控 + Cloudflare DDNS 网页
纯标准库 Python：自动温控曲线 + 手动 0-9 档、RGB 纯色/特效/随温度/彩虹/呼吸、夜间静音、75°C 过热全速、登录密码+限流；同页 DDNS 绑定域名到家庭动态 IP、小黄云开关、自动同步。

### 6. 网页版迅雷 Docker
cnk3x/xunlei，host 网络，数据在 /home/sam/xunlei/data，下载到 160G 电影盘，网页账号密码登录，防火墙限制仅局域网。登录提示账号风险是迅雷风控，去 i.xunlei.com 自助解封。

### 7. Kodi 中文电影墙 + 硬件解码
简体中文语言包 + 思源黑体解决方框；TMDB 中文刮削；硬解黑屏解法：useprimedecoder=true、useprimerenderer=0（DIRECT 直通）、关硬件去隔行，H.264 1080p / H.265 4K 硬解 CPU 约 19%；固定 60Hz 输出；yg 命令一键切换 2.0/5.1/7.1 声道。

### 8. 安全加固
清理防火墙过期规则；SMB/迅雷/Kodi 端口仅局域网；SSH 禁 root 直接登录（sudo -i 不受影响）；fail2ban 错 3 次封 1 小时。

## 🕳️ 踩坑记录

| 问题 | 原因 | 解法 |
|---|---|---|
| 改系统文件 Operation not permitted | 宝塔 immutable 锁定 | chattr -i 后改 |
| OpenList UNIQUE constraint | Alist 角色格式不兼容 | 副本上先转换 |
| Kodi 硬解黑屏 | DRM PRIME + GLES | DIRECT 直通渲染 |
| Kodi 中文方框 | 字体无中文字形 | 思源黑体替换 |
| 便携屏黑屏 | EDID 报 75Hz | 固定 60Hz |
| Kodi 没声音 | 音频落到耳机口 | 指定 HDMI 设备 |
| 迅雷账号风险 | 账号风控 | i.xunlei.com 解封 |
| 小米蓝牙 Mesh 灯不支持 | 官方集成砍蓝牙 | 换 Xiaomi Miot Auto |
| 开机 NTFS 盘未挂载 | udev 事件未触发 | 开机扫描服务 |

## 🔒 安全说明
所有密码、Token、API Key 均未包含在本仓库中，配置文件权限 600 只存在本机。

## ☕ 支持一下 / Donate
如果这个项目对你有帮助，欢迎请我喝杯咖啡 ☕
- Wise: https://wise.com/pay/me/augustinec105

<div align="center">

**⭐ 如果对你有用，点个 Star 支持一下 ⭐**

</div>
