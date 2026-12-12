# 幺幺踩点换主角 · yaoyao-remix

**把一张主体照片和一段参考视频直接发给 Agent，说「生成同款」。** 照片决定主角长什么样，视频决定怎么动。Skill 会准备提示词，让平台的视频模型替换中央主角和画面边缘的所有分身。

[下载双素材版 Skill](https://github.com/guangyuniu8023-arch/yaoyao-remix/releases/download/v2.0.0/yaoyao-remix.zip) · [下载手机用参考视频](https://github.com/guangyuniu8023-arch/yaoyao-remix/releases/download/v2.0.0/yaoyao-reference-720p.mp4) · [查看分镜](SKILL.md#动作表)

## 手机端使用

1. 将本仓库链接发给支持从 GitHub 导入技能的 Agent，或使用上方的 Skill ZIP。已安装旧版时请更新或重新导入，确认出现「双素材版」。
2. 将参考视频保存到手机相册或文件中。可以用自己的视频，也可以下载上方的白底猫咪参考片。
3. 在**同一个对话**里点「＋」，选中主体照片和视频文件发送。两份素材可以分开发，顺序不限。等待视频上传完成，确认聊天中能看到一张图片和一段可播放的视频。
4. 发送「生成同款」，也可以加上你想保留的特征。

> 生成同款。把视频里的猫和边角分身全部换成照片中的黑棕色小博美，保持它的毛色和体型，保留原视频的镜头、节奏和原声。

如果刚才已经传了小狗照片，只需在原对话补发视频。请直接上传 MP4，粘贴下载链接或发送视频封面都不能代替视频附件。

## 两种参考片任选其一

| 文件 | 规格 | 用途 |
| --- | --- | --- |
| [手机版 MP4](https://github.com/guangyuniu8023-arch/yaoyao-remix/releases/download/v2.0.0/yaoyao-reference-720p.mp4) | 720 × 1280，30 帧/秒，H.264 + AAC | 建议先用这一版 |
| [4K 原片](https://raw.githubusercontent.com/guangyuniu8023-arch/yaoyao-remix/main/assets/reference.mp4) | 2160 × 3840，60 帧/秒，HEVC + HE-AAC | 用于支持该格式的平台 |

两版都是约 12.24 秒的竖屏视频，带原声。开场抬头弹起，约 3 秒后分身从四周探入，接着依次向右上方、镜头正中和下沿探近，最后以正脸近景结束。

## 平台要求

Agent 需要能把用户上传的图片和视频同时传给视频编辑模型。技能不包含模型调用脚本，不需要从仓库中读取视频。实际画质、动作还原程度与原声保留效果取决于平台。如果模型只接收一张首帧图，请切换到支持双素材的视频编辑或主体替换模式。

## 许可证

[MIT](LICENSE) © 2026 guangyuniu8023-arch
