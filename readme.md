<h1 align="center">deltarune-ddd-ch1</h1>

<h3 align="center">
重构想 <a href="https://deltarune.com">deltarune</a>.
</h3>

<div align="center">
<img src="https://img.shields.io/github/repo-size/Bli-AIk/deltarune-ddd.svg"/>
<img src="https://img.shields.io/badge/license-0BSD-brightgreen"/>
<img src="https://img.shields.io/badge/license-AGPLv3-red"/>
<img src="https://img.shields.io/badge/license-CC0-lightgrey"/>
<img src="https://img.shields.io/badge/license-CC_BY--NC--SA-orange"/>
<img src="https://img.shields.io/github/last-commit/Bli-AIk/deltarune-ddd.svg"/>
<br>

---

|           英语            | 简体中文 |
| :-----------------------: | :------: |
| [English](./readme_en.md) | 简体中文 |

<br>
<img src="https://img.shields.io/badge/^     \-/     ^-000000?style=for-the-badge&labelColor=FFFFFF" />
<br>
<img src="https://img.shields.io/badge/Touhou-Project-1E2569?style=for-the-badge&labelColor=C41A5B&logo=taichilang&logoColor=white" />
<br>
<img src="https://img.shields.io/badge/Deltarune-001225?style=for-the-badge&labelColor=001225&logo=undertale&logoColor=ff0000" />
<br>
<img src="https://img.shields.io/badge/Kristal-6A5ACD?style=for-the-badge" />
<br>
</div>

## Kristal 版本支持

| Kristal                                                                                                                       | deltarune-ddd |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------- |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/eeb62345937bb572561174d973d8e51f6327c869) (`eeb6234`, 2026-12-07) |               |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/eaf9e0ef4472f2a8090a76fc8b6194230c3e30f7) (`eaf9e0e`, 2026-10-18) |               |

<details>
<summary>速通废话，实事求是……</summary>

Deltarune DDD（Distant, Divergent Dream）是一个以 Deltarune 为主体、借东方秘封俱乐部相关专辑结构和音乐氛围，，用类似 MAD/AMV/BGA/音 MAD PV 式视听语言重新导演章节演出的同人游戏项目。

它受到了 Undertale DDD 的启发，但和那个作品并不完全相同……差异很大。也许和其他作品也是。

我认为它不是传统意义上大改设定、重写世界观同人游戏作品，也不适合称作平行宇宙（AU）。尽管我对其他人如何称呼完全没有意见。
它可能更接近一个音乐驱动的，重构想的 Deltarune：原作剧情仍然是主体，但章节结构、场景节奏、过场和战斗演出，会尽量借用东方秘封俱乐部专辑的结构、曲目和氛围来重新组织。

简单来说。把 Deltarune 重新剪辑、重新分镜、重新导演一遍。大概如此。

</details>

## 重构想

> 我听说过这样一个作品。
>
> 它的作者，即是一位独立的制作人，也是一位神级的作曲家。
> 它的主角——两位学生，性格一动一静。
>
> ta们在课堂之外，展开活动——
>
> 寂静神秘的*开端*、超现实科幻的*梦境*、怀旧而并不漫长的*旅程*、宇宙般庄严宏伟的*氛围*……
>
> 由此共同跨越 _梦_ 与 _现实_ 的境界。
>
> ……
>
> 而我们都知道，这个作品的名字。
> 那便是——

**[ZUN的音乐CD系列](https://thwiki.cc/%E5%AE%98%E6%96%B9%E9%9F%B3%E4%B9%90CD#ZUN%E7%9A%84%E9%9F%B3%E4%B9%90CD) / [deltarune](deltarune.com).**

这便是重构想的源头了。

## 何为重构想-为何重构想

我们总是能找到各种各样的名词来阐释“改编”。有人喜欢称之为 _二次创作_，也有的喜欢叫它 _同人作品_；有人会把它捧作 饭制游戏*，还有人喜欢以 *平行宇宙\* 一概而论之——侧重点，各有不同。

我却拿出了一个看上去还是蛮新的词儿。**“重构想”**。

我，对我热爱的作品，有一种肤浅的热爱。

我爱这个作品带来的某些气质和风格。虽然，它们大多数可能都是浮于表象的。

我不是游戏理论家。我无法探究到某个作品的方方面面——它的历史，现实，未来，相关联的一切事情——我并不清楚。

所以，我只能对它们有一种，肤浅的热爱。

而在这层肤浅的热爱上，我便也浅浅的意识到，_秘封俱乐部_ 与 _deltarune_ 的某些相通之处。

一个是我近年来最喜欢的音乐专辑系列——一个是某种意义上让我感到启发与共鸣的游戏作品。

这是一种共鸣。危险而又奇妙的共鸣。

我想把它们结合起来。把它们之间结合起来。把它们和 [曾经](#"DDD"是一种致敬) 的某些念想结合起来。把它们和[未来](#这个项目的趋向……)结合起来。

Reimagining —— 其意为重新想象/重构。

也许是某种意义上的幻想。

幻想一切重新开始，以一种——更熟悉又陌生——更有趣的重新演绎——或者更加把自己的某些，想投入到作品中的想法、感情、或者创造力（倘若我还有的话），把它们揉进去——的梦。

为此，我总算是下定决心，将将其[从无到有](#……以及技术栈选择)，进行构建。

至于结果如何……那便没人知道了。

###### 毕竟创作是件吃力不讨好的事情。

###### 但我总归得去做。

## "DDD"是一种致敬

###### 哇。无比正确的，显而易见的废话。

好吧，如果对我自己来说，这确实是废话。但也许真的有人不知道——deltarune 的 '精神前作'——UNDERTALE，有一个在当年还算是很有名气，名为 **[UNDERTALE DDD](https://undertale-au.fandom.com/wiki/Undertale_Distorted,_Distinctive_Destiny)** (_Undertale: Distorted Distinctive Destiny_) 的改编作品的。

那是一个动画系列，由 YouTuber Theking35 制作——一个以现在的眼光来看，有些粗糙，中规中矩的动画系列作品。

作为 undertale x touhou 的代表性作品，它一直给了我很深的印象——尽管就现在而言，也许只有印象分在整体占比中真的上了大分。

但我也确实想给这个项目起一个能让人印象深刻的名字。再加上我也是个起名废，而我印象里一直深深烙印着这个，与东方关系密切的词牌名，所以……

"DDD"是一种致敬。

致敬这个优秀的，让我印象深刻的作品；致敬那个可能远没有我印象里纯粹的，早期的创作时代。

也致敬这遥远分歧的梦。

## 这个项目的趋向……

虽然 [_“独树一帜”_](https://github.com/Bli-AIk/souprune) 之类的话已经被说烂了……

但客观（也许）的来讲。我想做的东西可能确实不是那么传统。

我最早是从动画开始做作品的，虽然没有留下什么好的作品；后来我又去写了点公式化的曲子，归根结底也就那样。

走向编程的方向后一去不复返，就迟迟难以回到最初的开始……忘记了如何踏踏实实的做作品，对一切只有朦胧的念想或渴求。

因此，我想做的东西，可能很不一样。这便是……“趋向”上的一些简单的，需要阐述的课题：

### 音乐导向

整个项目是以音乐为导向的。我将 秘封 和 dr 结合在一起的方式，便是将专辑和章节逐个映射。

而具体的演出，更多是印象为主导，而连续性相对可能会削弱——但我希望尽可能的能收得住。

### 超越视觉

deltarune 原作，某些程度上是极简主义的。至少我印象里还记得，undertale 的艺术设定集中，有“刻意营造粗糙的质感”（可能原文并非如此，我记的也不对，但——呃，那么较劲干嘛呢……）……总之，也许我可以概括为，某种简约的倾向？

但，秘封的曲目氛围，以及我个人的一些想法——让视觉上的超越，成为了某种程度上的追求。

……希望这不会太烂俗，也不会太单调。我只能尝试。毕竟我嘛，大概完全不懂美学。哈。

## ……以及技术栈选择

> 我本来想用 macroquad 一点点造，结果发现轮子实在太大，最后还是接受现实，回到 Kristal 这边。

就是这样。

总而言之，我确实试过 `rust` 和 macroquad 那条路，也确实留下了一些实验。但要真把这个项目推进下去，继续从底层开始摞轮子，大概只会把自己先摞没。

所以，现在先把后端切到 `Kristal`。少造点轮子，多做点内容。

开发环境通过子模块提供简体中文语言库、kristal-object-selector-plus 场景编辑器和 terminal-cli
交互式调试控制台；后两者只在 dev mode 使用，不属于发布内容。

<details>
<summary>旧版技术栈选择留档</summary>

> 我不想半路跑回C#又不想一头扎入lua还要避免过度工程化因此我只能选择macroquad.

就是这样。

总而言之，我已经深入 `rust` 而无法回头。既然如此，我就尽可能从最简单的地方开始，大大方方走向极简主义。

……一点点摞起来一切。

</details>

## 哦对了，许可证

本项目是完全开源的。它的所有代码、相关资源（当然，明确可能涉及侵权的专有资源，如秘封原曲等……可能不会包含在内）均为开源。但其中，涉及其他作品的资源内容，以对应作品/作者的版权许可为准。侵权删除。

对于所有我本人（Bli_AIk）编写的代码，采用双重许可——您可以在以下许可证中任选其一：

- [0BSD](./LICENSE-0BSD): 你几乎可以对代码做任何事，包括商用、闭源和修改。甚至都不用保留原作者的署名。只要别因为出了问题来找作者负责就行。
- [AGPLv3](./LICENSE-AGPLv3): 你可以自由使用和修改代码。但如果把修改后的版本提供给别人使用，即使只是通过服务器提供服务，也需要公开源码。

对于所有我本人（Bli_AIk）制作的素材、文本、视听资料等资源，采用双重许可——您可以在以下许可证中任选其一：

- [CC0](./LICENSE-CC0): 你可以像使用公有领域作品一样自由使用所有资源。
- [CC BY-NC-SA 4.0](./LICENSE-CCBYNC-SA): 你可以转载、修改和分享，但需要注明作者，不能用于商业用途，而且修改后的版本也要继续按同样规则发布。

您随意选。我认真的。

顺带一提，由于此项目是完全开源的——下载游戏的时候，务必在官方渠道下载。

不然别人瞎改代码乱分发，塞点乱七八糟的东西进去，出了问题，不关我事:p

## 欢迎贡献（？）

但，请您别对我，我也别对您，抱太大期望。

感谢。

### Android 发布签名与升级

正式 tag 的编译版 APK 需要四个仓库 Secrets：
`ANDROID_SIGNING_KEYSTORE_BASE64`、`ANDROID_SIGNING_STORE_PASSWORD`、
`ANDROID_SIGNING_KEY_ALIAS`、`ANDROID_SIGNING_KEY_PASSWORD`；公开仓库变量
`ANDROID_SIGNING_CERT_SHA256` 保存签名证书的 SHA-256 指纹。
每个项目使用自己的长期 keystore，派生项目不能复用模板的签名密钥。
配置缺失或证书不匹配时，CI 会阻止 Android 发布。

发布 tag 必须为 `vMAJOR.MINOR.PATCH`，编译版 APK 的版本码为
`major * 1000000 + minor * 1000 + patch`；minor、patch 均不得超过 999，结果需在
`1..2100000000` 内。上传前会校验证书、包名、版本码和版本名称。
PR 构建继续使用调试签名，不读取发布 Secrets。套包 APK 保留官方 LÖVE 壳的包名和版本，
仅用于本地实验和测试；正式 tag 发布编译版 APK。

旧版 APK 使用过不同的临时签名，Android 无法用新证书直接覆盖安装。
请先导出存档，再卸载旧版、安装新版并恢复存档。此后使用同一长期密钥签名的编译版可以覆盖升级。
请离线加密备份 keystore、别名、密码和证书指纹；密钥丢失后将无法更新已安装的应用。
