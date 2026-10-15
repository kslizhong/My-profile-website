---
title: "搭建个人工作台部署一些工具的每周操作记录Week of October 12th"
date: 2026-10-15T00:00:00+08:00
draft: false
tags: ["本地记录", "智能体", "断网运行"]
description: "搭建个人工作台部署一些工具的每周操作记录Week of October 12th"

---
电脑配置：
台式机：GMK-EXO2 AIMAX365, 128GB 2T
智能体：Opencode
云模型：Deepseek-V4-Flash/MiniMax M3
本地模型：Qwen3.8 27b, Qwen3.6-35B-A3B，sensevoice onnx, fast-whispter,whisper系列模型

笔记本电脑：联想thinkpad T14p 32GB,  图形卡128MB，存储1T
智能体：Opencode/Workbuddy/Zcode
云模型：Deepseek-V4-Flash/MiniMax M3（图像处理优秀）/GLM-5.3-flash
本地模型：Qwen3:8b 

---
这段时间在笔记本和台式机上都部署了类似于typeless的实时语音转换为文字的功能，两台机器上分别使用了不同的配置。笔记本上是前端UI为whispering，funasr-server配上Paraformer模型和CT-Transformer标点模型， 转换成带标点的文字，再自动粘贴到当前光标在的位置。台式机上则采用了handy和自己的内置模型来录音，加标点的LLM则重复利用了Qwen3.6-35B-A3B本地部署的模型。等用了一段时间后再来迭代。

思考：hermes agent可以用来完成一些下载任务和问答活动，这样子它的记住用户喜好的能力能够得到最大化的利用。Workbuddy虽然harness功能一般，但是胜在类似于hermes又有免费的积分使用。opencode能用来进行一些复杂的配置和次抛代码的写作，搭配deepseek使用很方便。

<本博客更新频率预计本周一篇，因为是手搓，速度比较慢>
<同名博客kslizhong.cn; my-profile-website.pages.dev>

