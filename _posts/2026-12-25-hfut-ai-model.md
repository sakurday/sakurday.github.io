---
title: 免校园网将学校 AI 模型接入到 dsh 等工具
description: 1
topic: AI
icon: note
---

# 第一步

从信息门户打开那个 AI4S 科研一体化平台，进去创建一个 API 密钥

# 第二步

停留在此页面，打开你浏览器的“检查”/“审查元素”/“开发者工具”，切换到“网络”选项卡，然后点击刷新此页面，这时开发者工具会出现很多东西。直接点第一个带 GET 字样的东西，右边会有消息头，从里边找到 `Cookie: xxxxxxxxx`，把 `xxxxxxxxx` 复制备用

# 第三步

下载 Caddy，[点击跳转下载页面](https://caddyserver.com/download)，在上面 Platform 选择你的电脑平台，一般来说直接选 Windows amd64 就好了，点击右边的蓝色下载按钮。

然后把这个 exe 文件放到一个文件夹下，你可以在 C 盘创建一个文件夹，比如 `C:\hfutai`

将你下载的 exe 放进去

然后在此文件夹新建一个文件 `Caddyfile`

最终，这个文件夹应该有两个文件，一个是 `caddy_windows_amd64.exe`，一个是 `Caddyfile`

# 第四步

用文本编辑器打开 `Caddyfile`，填写：

```
http://127.0.0.1:8787 {
	rewrite * /http/77726476706e69737468656265737421a1a013d2746126022a5bc7fec802{uri}

	reverse_proxy https://webvpn.hfut.edu.cn {
		header_up Host webvpn.hfut.edu.cn
		header_up Cookie "第二步里你复制的cookie"
		header_up -Origin
		header_up -Referer
		header_up -X-Forwarded-Host
		flush_interval -1
	}
}
```

保存。

接下来打开 cmd 或 PowerShell，输入 `cd 这个文件夹`

依次执行以下命令，你应该能看到这些输出结果：

```
.\caddy version
v2.xx.x h1:xxxxxxxxxxxxxxxxxxxxxxxx

.\caddy.exe fmt --overwrite
滚木

.\caddy.exe start
一堆东西
```

# 第五步

接下来你可以打开你的 DeepSeek Harness，添加模型了，地址填 `http://127.0.0.1:8787/v1`