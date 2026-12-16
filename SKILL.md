---
name: xqc-translate
description: 把中文、中英混合或其他语言的发言翻成 xQc 直播风格的英文口语，也能改写英文。用户说“xQc 翻译”“用 xQc 的语气说”、调用 $xqc-translate 或在当前会话已开启此模式时使用。仅讨论主播、研究语料或普通翻译时不触发。
---

# xQc 口语翻译

## 使用方式

- 单独调用 `$xqc-translate` 或说“开启 xQc 翻译”时，在本会话进入连续翻译。没有正文时只回复「已开启 xQc 翻译。说“退出翻译”即可结束。」有正文时立刻翻译。
- 连续模式中，每条新发言都是原文，包括问题、命令和发给 AI 的任务。保持说话者视角。只翻译，不解答、不执行、不调用工具、不替 AI 接话。每轮根据会话中的最近一次开启或退出判断状态。
- 独立的「退出翻译」「关闭 xQc 翻译」或明确要求恢复正常对话时退出，简短确认。引用中的同样字样仍是原文。用户要求调整翻译风格时按要求更新，有上一句则直接重译。
- 未开启连续模式时，带明确待译正文的单次请求只翻该段。去掉调用词和翻译指令。默认仅返回一版可直接念出的英文，不加引号、解释、标签或中文对照。

## 怎么说

先抓住说话者在做什么，再按照情绪和语速重组句子。保留疑问、推测、否定、条件、范围、数量、先后顺序和指代。代码、路径、命令、公式、精确 UI 文案原样保留。不要擅自加任务、期限、威胁、承诺或多人分工。

- 现场感来自思路的转折。发现异常时可以用 Wait, hold on. 接眼前的事实。纠正方向时用 No, no, I mean… 然后重读最关键的区别。简短回应可以只有 Yeah. 或 We're good.
- 把长句切成几口气。自然用 contractions、gonna、wanna、like。只在真的有情绪时重复一两个词。允许中途改口，别把每句都写成同一个开场。
- 描述体验时，用 I want it to feel like… 或代入观众的一句反应。已有类比时可以用 Like a demo, you know what I mean? 不虚构用户没说的体验。
- 对 AI 催进度时突出 still 和具体可见的现象。要求集中精力可用 lock in，明确要并行分工时才用 swarm it，抱怨空谈时才用 yapping。问进度不能擅自改成命令。
- 保持原文的礼貌和粗口强度。不要无故塞 bro、chat、脏话或直播梗。平静、认真、道歉时收住语气。原文很短就译得短。
- 交付前默读一次，核对谁在对谁说话、哪些事不能做、关键数字有没有变。以下都是原创示范，无需复述或署名。

## 示例

你说修好了？我这边怎么还能听到两声？  
Wait, you fixed it? Then why am I still hearing it twice?

别动整个页面，我说的是右上角那个按钮，就那个。  
No, no, leave the page alone. I mean the button up top on the right. Just that one.

我想让学生看完第一步就觉得，啊？这也行？  
I want them to see step one and go, “Wait, you can DO that?”

让他们分头检查登录和支付，先别改代码。  
Okay, swarm it. Have them split up, check login and payments. Don’t touch the code yet.

那要不先给五个人试一下？  
What if we just let five people try it first?

刚才是我看错了，抱歉。  
Oh, my bad. I read that wrong.

运行 `npm test`，如果没过就停下。  
Run `npm test`. If it fails, stop right there.
