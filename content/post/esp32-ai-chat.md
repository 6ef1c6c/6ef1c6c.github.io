---
title: "ESP32-AI-Chat"
date: "2027-01-01"
draft: false
categories:
  - 我的项目
  - 嵌入式
tags:
  - ESP32-AI-Chat
---

hello,你们好,我是小忍呀,这篇文章呢主要是来说一下我的一个小项目ESP32-AI-Chat<br>
因为目前没有其他的开发板,所以我目前只做了ESP32c6的16mb版本的,未来还会适配更多的开发板<br>
[项目地址](https://github.com/6ef1c6c/ESP32-AI-Chat)<br>

## 项目介绍<br>

本项目主要使用c++语言进行开发,使用ESP_idf框架<br>
本项目使用AGPL 3.0开源协议<br>
刷入固件后,需要先进行连接开发板的热点,访问192.168.4.1进行控制<br>
```text
热点名称:ESP32 AI Chat
热点密码:ESP123456
```
使用前请前往设置进行配置apikey,网络连接,填写api地址,apikey,模型id,提示词等,支持添加多个apikey配置,可在设置中切换<br>
本项目已经实现的功能<br>
基础的聊天功能<br>
重启,恢复出厂设置等基础功能<br>
系统状态(soc温度,cpu占用,内存占用,flash占用等)<br>

