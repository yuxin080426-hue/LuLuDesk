# LuLuDesk 0.3 · 噜噜和噜妹

[**下载 Windows 免安装版**](https://github.com/yuxin080426-hue/LuLuDesk/raw/refs/heads/main/LuLuDesk-0.3-win-x64.zip)　·　[看 24 秒演示](https://github.com/yuxin080426-hue/LuLuDesk/raw/refs/heads/main/LuLuDesk-24s.mp4)

你敲键盘，噜噜跟着敲。你移动鼠标，噜妹跟着动。打几个字，停手约 4 秒，等他们偷偷牵手，再按一下键。

![噜妹在左使用鼠标，噜噜在右敲键盘](preview.png)

## 开始使用

支持 Windows 10 / 11 x64，需要 .NET Framework 4.8。下载上面的 ZIP，解压后双击 `LuLuDesk-Windows\LuLuDesk.exe`。首次启动时，两只会出现在主屏左下角。已有旧版请先从系统托盘退出。

**默认会在桌面短暂显示按键名称。** 输入密码或共享屏幕前，请先在托盘菜单暂停键鼠联动。也可以右键角色，进入「专属工位」切到「仅跟节奏」。程序不保存输入文字、按键序列或鼠标轨迹。

| 想玩什么 | 怎么触发 |
| --- | --- |
| 双人跳舞 | 用鼠标中键点角色，跟着节拍按左键。可在「陪伴设置」开启动作音效 |
| 打地鼠 | 右键角色，在首页选「打地鼠」。移入草地控制噜妹，瞄准噜噜后按左键挥锤 |
| 牵手小跑 | 拖住噜妹帽子上的小芽 |
| 投喂 | 点噜妹的纽扣或噜噜的肚脐，把零食拖到嘴边 |

右键可提前结束跳舞或小游戏。右键角色打开「互动指南」可查看全部 18 项互动。找不到角色时，右键系统托盘里的 LuLuDesk 图标选择「找回搭档」。

## 让豆包工作帮你安装

> 请从 GitHub 仓库 yuxin080426-hue/LuLuDesk 的 main 分支下载 LuLuDesk-0.3-win-x64.zip，按 README 核对 SHA-256，通过后解压到 D:\LuLuDesk（没有 D 盘就用当前用户的应用目录），为包内的 LuLuDesk.exe 创建桌面快捷方式并启动。不要覆盖已有文件、添加开机启动或关闭系统防护。

免安装 ZIP 的 SHA-256 校验值为

```text
68554E2F9E2C80E98E7443F0ED1D151B8A02F94C237102BB9C957EFB40A7B877
```

本版程序未签名。若文件校验失败或系统阻止运行，请停止安装。程序不添加开机启动。退出后可直接删除解压目录，个人设置及互动进度保存在 `%LOCALAPPDATA%\LuLuDesk\preferences-v3.txt`。

本仓库仅提供 Windows 体验包、使用说明和预览。演示使用模拟输入和示例桌面。
