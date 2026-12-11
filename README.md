# 童澄 AI 侧边栏助手

电脑 Chrome 使用的教学扩展。老师可以起草课后评语、审校题目和辅助沟通；学生可按需安装，用分步提示做作业、用评测结果排查代码错误。平时做作业和交代码无需安装。

**[下载最新版 Chrome 扩展 ZIP](https://github.com/aotian/tongcheng-ai-sidepanel/releases/latest/download/tongcheng-ai-sidepanel-chrome.zip)** · [查看最新版本号和更新说明](https://github.com/aotian/tongcheng-ai-sidepanel/releases/latest)

## 图解

[教师功能图](guides/teacher.png) · [Chrome 安装图](guides/install.png) · [学生使用图](guides/student.png)

## 第一次安装

1. 下载 ZIP 并解压，把扩展文件夹放在准备长期保留的位置。
2. 在电脑 Chrome 地址栏输入 `chrome://extensions`，打开「开发者模式」，点击「加载已解压的扩展程序」。
3. 选择打开后能直接看到 `manifest.json` 的那一层文件夹。
4. 切到教学网页，点击工具栏的拼图图标，打开「童澄 AI 侧边栏助手」，登录自己的童澄账号。

## 已安装，如何更新？

1. 打开上面的「最新版本号和更新说明」，与 `chrome://extensions` 中显示的已安装版本比较。
2. 如有新版，下载并解压 ZIP。将里面的文件覆盖到**上次加载的同一个文件夹**，确保 `manifest.json` 仍在原位置。
3. 在 `chrome://extensions` 找到「童澄 AI 侧边栏助手」，点击圆形箭头「重新加载」，确认版本号已更新。关闭旧侧边栏，再到教学网页打开。

此安装方式由使用者手动更新。请保留原扩展文件夹。

## 后续版本发布

维护者为每个正式版本创建 GitHub Release，标签采用 `vX.Y.Z`，记录更新内容并设为 Latest。将经过校验的 Chrome ZIP 作为附件上传，附件名固定为 `tongcheng-ai-sidepanel-chrome.zip`，这样群里的下载链接始终指向最新版。按钮或安装流程有变化时同步更新图解。
