# 吸血鬼小姐 Seria

**Codex + Antigravity**　·　[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)　·　[@YOUTH368](https://github.com/YOUTH368)

<p align="center">
  <a href="media/seria.mp4"><img src="media/cover.jpg" width="44%" alt="吸血鬼小姐 Seria，点击查看完整短片"></a>
  <img src="media/moods.gif" width="44%" alt="微笑、开心、俏皮、害羞、惊喜、冷淡、困倦和坏笑的连续演示">
</p>

<p align="center"><a href="media/seria.mp4"><strong>▶ 20 秒宣传片</strong></a>　·　<a href="media/cover.jpg">封面</a>　·　<a href="patches/README.md">引擎补丁与使用说明</a></p>

从一张白紫非对称礼服立绘开始，我把 Seria 拆成 87 层。转头时，银色发辫别在披肩上，另一侧的卷发轻轻回摆。试着看她眨眼，笑起来时还能看到一颗小虎牙。

## 看哪里

| 时间 | 镜头 | 观察细节 |
| --- | --- | --- |
| 00:00 | 近景 | 视线跟随、单眼眨眼、嘴角与小虎牙 |
| 00:04 | 全身 | 非对称礼服、裙摆缎带与银链 |
| 00:07 | 从衣领到眼睛 | 发辫与披肩的连接处、另一侧的卷发 |
| 00:10 | 八种表情 | 微笑、开心、俏皮、害羞、惊喜、冷淡、困倦、坏笑 |

下载仓库后，双击打开 [index.html](index.html) 可播放短片，点击表情名称可以定格到对应画面。页面完全离线运行，使用预先录好的 WebGL 2 画面。

## 从 58 层到 87 层

模型按引擎分组统计，面部 37 层、身体和服装 19 层、头发 16 层、配饰 13 层、头部 2 层。工作画布为 1530 × 2720，宣传片为 900 × 1200、24 fps。

我最先注意到的问题，是她一转头，太阳穴旁边就多出一组重叠的发饰。静止时两层刚好重合，动起来才看出了错位。

1. **先补全头发，再让发束动起来。** 我去掉了蝙蝠、玫瑰和交叉发夹，补画被遮住的银发，保留原画一侧编发、另一侧卷发的轮廓。把刘海和鬓发拆开以后，发根共用同一段头部运动，发梢才各自摆动。
2. **一条发辫有两个固定点。** 发根跟头走，胸前的辫尾又别在披肩上。只绑定头部，转头时辫尾就会滑过衣领。我让发辫从上到下逐渐跟随披肩，旁边的卷发则保留自由回摆。
3. **把单眼眨眼当作检查动作。** 一只眼闭合、另一只眼继续看向侧面时，最容易看清高光和眼睑有没有错位。我把虹膜、瞳孔、主副高光分开，再让它们和睫毛共用同一条闭眼线。小虎牙也单独拆出，方便检查笑起来时它和嘴唇的位置。

## 仓库内容与署名

- **制作工具**　Codex + Antigravity。使用 [Misakago / LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) 完成 WebGL 2 角色展示。
- **代码**　展示页及引擎补丁使用 [AGPL-3.0](LICENSE)。补丁只包含 TypeScript 源码差异，详见[适用版本和参数](patches/README.md)。
- **角色与媒体**　角色素材署名为 Seria character pack for langcore-live2d-studio。角色包标注 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)。仓库中的短片、动图和封面用于作品展示，不在代码许可范围内。请同时参阅[上游美术与模型资产说明](https://github.com/Misakago/langcore-live2d-studio/blob/bfff90880b38b0b2d6ed26f7e643dcc3e6d126b6/docs/ASSETS_LICENSE.md)。

本仓库提供展示和制作经验，不包含角色源贴图、PSD、可运行的角色包或 Cubism `.moc3` 文件。
