# Yuki · 形象来源与使用说明

Yuki 是 Peiheng Li（Yuki Li，[@dogeheng](https://github.com/dogeheng)）在 dsh-omni 控制台、个人主页和互动演示中使用的非官方同人形象。

## 设计来源

- **鲸鱼娘「大肥鱼」**。角色原型为[上善无形](https://space.bilibili.com/4456176)的[「溟月」](https://t.bilibili.com/1231980045693616162)，DeepSeek 女仆造型二次设计为 [ZipZipPipe](https://space.bilibili.com/4168597)。Yuki 沿用了鳍状耳朵、蓝白女仆裙和鲸鱼围裙等元素。[ZipZipPipe 的公开署名与许可说明](https://www.bilibili.com/list/4168597?bvid=BV18Cto67EVN&oid=117206788609576)指向上述原作动态。
- **雪之下雪乃**。深色直发和克制的神态参考了《我的青春恋爱物语果然有问题。》中的[雪之下雪乃](https://www.tbs.co.jp/anime/oregairu/character/chara02.html)。[原作渡航，角色原案ぽんかん⑧](https://www.tbs.co.jp/anime/oregairu/1st/staffcast/)。

## 这版是怎样做的

项目以一张融合参考图、鲸鱼女仆造型和雪乃的神态为参考，用图像生成工具重新绘制了深蓝长发、蓝灰眼睛的 Q 版全身像。随后将身体、手臂、耳朵和表情分层，用 Canvas 2D 实现挥手、眨眼和悬停反应。主页问候动图由这套程序录制。项目没有使用 Live2D Cubism 模型。

制作记录可查看[全身立绘](https://github.com/dogeheng/dsh-omni/blob/11647188b1f06c32311f8edb417d5d5fe10743a4/packages/bridge/public/console-assets/mascot-generation.json)、[部件拆分](https://github.com/dogeheng/dsh-omni/blob/11647188b1f06c32311f8edb417d5d5fe10743a4/packages/bridge/public/console-assets/mascot-rig-generation.json)和[表情图层](https://github.com/dogeheng/dsh-omni/blob/11647188b1f06c32311f8edb417d5d5fe10743a4/packages/bridge/public/console-assets/mascot-expression-generation.json)。

## 使用范围

仓库的 MIT 许可适用于相应代码。涉及 Yuki 的立绘与图层（`mascot*.png`、`mascot*.webp`）、问候图（`hello-*.png`、`hello-*.gif`）和演示截图中的角色图像，另有以下来源和使用条件。

- 鲸鱼娘设计及其适用的改编部分遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)。分享时请保留作者、来源和许可链接，注明改动，限非商业使用，分享改编作品时沿用相同许可。
- 雪乃及相关作品的权利归各自权利人。具体参考图和早期表情包的作者与许可尚未全部核实。本说明不为这些素材或整套合成图授予额外权利，也不改变先前有效的许可。

如能补充原图出处或更正署名，请[提供原始发布链接](https://github.com/dogeheng/dsh-omni/issues/new)。

---

# Yuki · Artwork credits and reuse

Yuki is an unofficial fan interpretation used by Peiheng Li (Yuki Li, [@dogeheng](https://github.com/dogeheng)) in dsh-omni, the GitHub profile and the interactive demo.

The whale maid design traces back to [上善无形](https://space.bilibili.com/4456176)’s character [溟月](https://t.bilibili.com/1231980045693616162) and [ZipZipPipe](https://space.bilibili.com/4168597)’s DeepSeek maid interpretation. The fin-shaped ears, navy and white dress and whale apron draw on that design. [ZipZipPipe’s attribution and license statement](https://www.bilibili.com/list/4168597?bvid=BV18Cto67EVN&oid=117206788609576) links to the original post.

The straight dark hair and reserved expression draw on [Yukino Yukinoshita](https://www.tbs.co.jp/anime/oregairu/character/chara02.html) from *My Teen Romantic Comedy SNAFU*, [written by Wataru Watari with original character designs by Ponkan⑧](https://www.tbs.co.jp/anime/oregairu/1st/staffcast/).

The three production records linked above document how a composite reference, the whale maid outfit and Yukino’s expression informed an AI-generated full-body chibi illustration. Separate body, arm, ear and expression layers support the custom Canvas 2D animation and the recorded greeting GIFs. No Live2D Cubism model is used.

MIT covers the applicable code. The following terms concern the character artwork in the mascot layers, greeting images and demo captures.

- The whale maid design and applicable adaptations follow [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Credit the creators, link to the sources and license, note changes, use the material only for noncommercial purposes and share adaptations under the same license.
- Rights in Yukino and her source material remain with their respective holders. Authorship and permissions for the individual reference images and early stickers have not all been verified. This notice grants no additional rights in those materials or the composite as a whole and does not change any valid prior license.

[Source links and credit corrections are welcome.](https://github.com/dogeheng/dsh-omni/issues/new)
