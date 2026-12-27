# 树莓派 4B 家庭服务器 + 电视盒子

一台 Raspberry Pi 4B（8GB）同时当家庭服务器和电视盒子的完整折腾记录，2026-12-27 一天内完成。系统 Raspberry Pi OS Lite / Debian 13，系统盘为 128G USB 硬盘。

## 这台机器现在跑什么

| 服务 | 用途 |
|---|---|
| Immich | 照片备份 |
| Home Assistant | 智能家居 |
| OpenList | 网盘聚合（由 Alist 迁移，配置全保留） |
| Samba | 局域网文件共享（千兆提速配置） |
| 网页版迅雷 (Docker) | 下载电影到 160G 硬盘 |
| Kodi 21.3 | 电影墙电视盒子，中文界面，硬件解码 |
| 风扇控制 + DDNS 网页 | 亚博 RGB 风扇温控、Cloudflare DDNS |
| 自建 blog / chat | Node.js Express |

## 一天内完成的工作

### 系统清理
- 修复报错：PAM 模块缺失、chrony 闰秒列表过期、UFW 日志刷屏、sendmail 主机名警告
- 删除宝塔软件栈（Nginx/PHP/MySQL/Redis/FTP/Memcached/phpMyAdmin），保留面板本体和自建网站
- 删除 CasaOS，SMB 共享定义固化进 Samba 主配置，不再依赖 CasaOS
- 经验：宝塔加固给系统目录加了 immutable 属性，改系统文件要先 chattr -i，改完恢复

### Alist → OpenList 迁移
- 用户/存储/设置全部保留，密码哈希不变
- 关键坑：新版用户角色格式不兼容，要先在数据副本上转换角色字段再切换
- 完整备份后再动正式数据

### 硬盘与共享
- 2TB exFAT 硬盘 + 160G NTFS 硬盘（整盘格式化为电影盘 film）
- USB 自动挂载：udev 规则 + 脚本，插入自动挂到 /media/devmon/<设备>-<卷标>，跳过系统分区，脚本永远 exit 0，fstab 全部 nofail，拔盘不影响开机
- 开机扫描服务补齐「开机前已插的盘」挂载（注意 ntfs-3g FUSE 进程的 KillMode）
- Samba 重装提速：SMB2-3、关签名/加密、socket 缓冲、sendfile、AIO

### 风扇 + DDNS 控制网页
- 亚博 RGB 风扇扩展板（I2C 0x0d）守护程序：自动温控曲线、手动 0-9 档、RGB 纯色/特效/随温度/彩虹/呼吸、夜间静音、75°C 过热强制全速
- 同一服务带 Cloudflare DDNS 管理页：绑定域名到家庭动态 IP、小黄云开关、自动同步
- 登录密码保护 + 登录限流

### 迅雷 Docker
- cnk3x/xunlei 网页版，下载到 160G 硬盘
- 网页账号密码登录，防火墙限制仅局域网访问
- 登录风控提示是账号问题，去 i.xunlei.com 自助解封，重置容器解决不了

### Kodi 电视盒子
- 中文界面（简体中文语言包 + 思源黑体字体，解决方框字）
- 电影墙：TMDB 中文刮削，海报/简介自动生成
- 硬件解码：H.264 1080p / H.265 4K。Debian 版 Kodi 的 DRM PRIME 默认渲染会黑屏，改直通（DIRECT）渲染 + 关硬件去隔行后正常
- 输出固定 60Hz（便携屏 EDID 不规范会报 75Hz 导致黑屏）
- 音频：HDMI 输出，默认 2.0 声道；yg 命令一键切换 2.0/5.1/7.1

## 脚本
- scripts/usb-automount.sh — USB 硬盘自动挂载
- scripts/yg — SSH 里输入 yg 切换 Kodi 音频声道

## 安全说明
所有密码、Token、API Key 均未包含在本仓库中，配置文件权限 600 只存在本机。

## 支持一下 / Donate
如果这个项目对你有帮助，欢迎请我喝杯咖啡 ☕
- Wise: https://wise.com/pay/me/augustinec105
