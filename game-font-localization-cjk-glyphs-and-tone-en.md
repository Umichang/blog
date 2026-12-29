---
lang: en-US
description: "Learn why the same character can look different in Japanese and Chinese and how to test game fonts for regional glyphs, readability, and tone on screen."
category: localization-voice-production
difficulty: green
---

# Whose Kanji Is That? Choosing Game Fonts Language by Language

[日本語](game-font-localization-cjk-glyphs-and-tone.md) ｜ English

> This English edition was translated from the Japanese original using DeepL and then rewritten with ChatGPT Work. This blog primarily presents practical work and case studies for game planners.

You’re playing an indie game in Japanese, halfway through a conversation, when you notice something a little off about one of the kanji in the dialogue box. Or perhaps you’re exploring a beautifully detailed castle. Someone speaks, and the dialogue box fills with lettering you remember from an old desktop PC. You can read every word, but suddenly the castle feels a little farther away.

A freelance engineer who goes by Needle wrote an English-language guide for developers explaining how Japanese text can end up displaying character shapes familiar to readers of another language. [[1](#ref-1)] Needle told ITmedia NEWS that, by a rough estimate, 40 to 60 percent of the Japanese localizations they’d seen had problems with fonts or other aspects of the presentation. Some were major releases from large studios. That figure reflects one reader’s experience with the games they encountered. [[2](#ref-2)]

When Japanese games come out in Chinese, players sometimes ask a similar question. Why would anyone choose that typeface for this dialogue? Translators choose how a character would phrase a line in another language. The way that line looks on screen deserves the same consideration.

**When players read the text in their own language, do they hear the game’s voice?**

***

## 1. One character can take different shapes across regions

Look at 刀 and 刃 side by side. Where does the extra stroke in 刃 start and end? If you write this character yourself, picture how you’d draw it.

Japanese combines Chinese characters, called *kanji* (漢字), with phonetic symbols called *kana* (仮名). Chinese uses Chinese characters alone. Unicode, the standard that gives characters a number so computers can work with text from around the world, calls each such number a *code point*. Where Unicode treats a character used in Japanese, Chinese, and other languages as the same character, it assigns a shared code point. This is known as Han unification. [[1](#ref-1)]

Simplified Chinese, used in mainland China and elsewhere, simplifies the shapes of many characters. Traditional Chinese, used in Taiwan and Hong Kong among other places, retains more of their earlier forms. In both, as in Japanese, the code point for 刃 is U+5203. Change the font, the collection of character designs used to display the text, and that extra stroke can change shape. The particular shape you see on screen is called a *glyph*. [[1](#ref-1)]

When Adobe introduced Source Han Sans (源ノ角ゴシック), it illustrated the difference with two characters. 骨 has three forms in the comparison. Simplified and Traditional Chinese each have their own, and Japanese and Korean share a third. For 曜, all four differ. As Adobe points out, details that might look minor to Western readers matter a great deal to people who read these characters every day. [[3](#ref-3)]

Even punctuation moves. The World Wide Web Consortium (W3C) publishes guidelines for laying out text on a page or screen. Its Chinese guidelines explain that punctuation in Taiwan and Hong Kong usually sits in the center of the space allotted to a character. In mainland China, it tends to sit close to the preceding character. The Japanese guidelines describe how commas and periods change position depending on whether the text runs vertically or horizontally. [[4](#ref-4)][[5](#ref-5)]

All three samples below run horizontally. Compare the top half of 骨 and the upper right of 曜. Then look at where the comma 、 and the period 。 sit inside their squares.

![From left to right, Japanese, Simplified Chinese, and Traditional Chinese (Taiwan). In 刃, the extra stroke crosses the long sweeping stroke in Japanese, sits apart from it in Simplified Chinese, and touches it in the Taiwan version. Only Simplified Chinese places the small square at the top of 骨 on the left. In the upper right of 曜, the Japanese strokes are horizontal and those in the other two versions are diagonal. In 漢字、かな。 the comma and period sit at the lower left of their squares in Japanese and Simplified Chinese and in the center in the Taiwan version.](image/source-han-sans-regional-glyphs.webp)

*Font used: [Adobe Source Han Sans (源ノ角ゴシック)](https://github.com/adobe-fonts/source-han-sans/tree/release/OTF) Regular, version 2.005. From left to right, Japanese (JP), Simplified Chinese (SC), and Traditional Chinese for Taiwan (TW).*

All three columns use the same type family. Source Han Sans comes in five versions covering Japanese, Simplified Chinese, Traditional Chinese for Taiwan, Traditional Chinese for Hong Kong, and Korean. Google offers the same glyph designs under the name Noto Sans CJK. A family like this lets you keep a consistent look across the game while giving readers the forms they’re used to. [[3](#ref-3)][[6](#ref-6)]

***

## 2. Why does a game show a different region’s glyphs or an older typeface?

Suppose the font you use for English dialogue has no glyph for 刃. The game engine, the software that runs the game, can look for the missing character in another font. This is called *font fallback*.

What happens if the engine checks a Simplified Chinese font first and a Japanese font second? If the first font covers U+5203, the search ends there. That’s one way a single character can look out of place in a line of Japanese. On Unity’s official forum, a developer described getting a mixture of Japanese and Chinese fonts after listing both as fallbacks. The two fonts covered some of the same code points. [[7](#ref-7)]

The player’s own device can supply the missing glyph, too. Stephan_B, who worked at Unity at the time, explained that Unity’s older text system had a built-in list of fallback fonts for each platform. UI Toolkit, Unity’s newer system for building menus and other interface elements, can also look for glyphs in fonts supplied by the device’s operating system (OS). [[8](#ref-8)][[9](#ref-9)]

Consider MS Gothic (ＭＳ ゴシック), a longtime fixture of Windows. According to Microsoft, Ricoh designed it and Microsoft licensed it as the default system font for Windows 3.1. As a rule, you can’t redistribute fonts that come with Windows. Having one on your computer doesn’t give you permission to bundle it with a game. [[10](#ref-10)][[11](#ref-11)]

When a game’s lettering reminds you of an old PC, the screen alone can’t tell you whether the developer chose that look. The team may have left out a Japanese font, leaving the player’s OS to supply one.

Cost can also narrow the choices. AUTOMATON’s English edition points out that developers working in English have inexpensive options. The sheer number of characters needed for Japanese makes high-quality fonts difficult and costly to produce, leaving fewer affordable choices. In 2025, major changes to the price of embedding fonts in games caused a stir among developers using LETS, a Fontworks service widely used in Japanese game development. [[12](#ref-12)][[13](#ref-13)]

Regional fonts are also available free of charge. Source Han Sans and Noto Sans CJK are available under the SIL Open Font License 1.1. [[6](#ref-6)] For details on checking licenses and integrating fonts into a game engine, see [our guide to font selection and implementation for game planners](game-font-selection-license-implementation-for-planners.md) (in Japanese).

***

## 3. Beyond legibility: carrying a game’s voice into another language

Imagine reading the same line aloud twice, first with solemn gravity, then with a hint of nostalgia. Translators choosing Japanese fonts make much the same kind of call. In August 2021, AUTOMATON reported on how translators made several of those choices. [[14](#ref-14)]

Mincho (明朝体) typefaces often have thin horizontal strokes, thicker verticals, and small triangular flourishes at the ends of horizontal strokes. Gothic (ゴシック体) typefaces have more even stroke widths. The two families play roughly the roles that serif and sans serif do in Latin typography. [Our earlier guide to choosing fonts](game-font-selection-license-implementation-for-planners.md) (in Japanese) looks at the impressions each tends to convey. Here, even two choices within the Mincho family tell different stories.

### Two Mincho faces, two different things to preserve

Translator Ryu Ito (伊東龍) chose Aozora Mincho (あおぞら明朝) for *Salt and Sanctuary* and *Dark Devotion*. Ito felt that Mincho suited dark fantasy and wanted the Japanese versions to retain the brooding atmosphere of the originals. [[14](#ref-14)]

For *Hollow Knight*, the clue was in the English prose. The original had an old-fashioned turn of phrase, and the developers wanted the Japanese dialogue to have a similar period feel. Ito chose Hannari Mincho (はんなり明朝). [[14](#ref-14)]

*Tacoma* takes place aboard a space station in 2088. To give the text a near-future feel, Ito picked Corporate Logo (コーポレート・ロゴ). [[14](#ref-14)] Is the type meant to carry the weight of the story, the way a character speaks, or a sense of when the action takes place? Once you know, you have something specific to look for as you compare fonts.

### Choosing how to show the English you keep

For *Blasphemous*, translator Yuta Kurosawa (黒澤勇太) used Ningyocho 16 (人形町16), a pixel font that builds characters out of small dots. In *Katana ZERO*, some text stayed in English to preserve the original atmosphere. Kurosawa asked the developers to keep the original English font for those passages, with the exception of stage names. When lettering is already part of the artwork, keeping its shape can be a deliberate localization choice. [[14](#ref-14)]

PLAYISM’s Taku Yamanaka (山中琢) highlighted the Japanese version of *Knights and Bikes* (すすめ！じでんしゃナイツ). Its Jiyucho Font (じゆうちょうフォント) looks like handwriting done with a thick marker. AUTOMATON’s writer saw it as a fitting choice for mischievous kids on an adventure. [[14](#ref-14)]

How do you narrow the field? The process can look much the same when a Japanese game is coming to English. One localization professional told PC Gamer about taking a screenshot, erasing the Japanese text, typing an English sentence into the dialogue box, and trying around a thousand fonts. Those same screenshots became the visual guide the developers received once the choices were down to a shortlist. [[15](#ref-15)]

Plenty of fonts look beautiful on a specimen sheet. Put the line back beside the speaker’s face and you can ask a more useful question. Does this sound like something that person would say?

***

## 4. When Japanese games come to Chinese readers

You’ve just arrived on the island in *Animal Crossing: New Horizons*. As you check in, something feels odd about the way the characters are talking to you. What caught the eye of a writer who goes by 微梨, writing for the Chinese games publication Gcores (机核), was the typeface used for every line of dialogue in the Chinese version. It was Zongyi (綜芸体／综艺体), a bold, decorative face used for headings. [[16](#ref-16)]

微梨 also found it particularly odd to see Xinwei (新魏体), a typeface inspired by calligraphic brushwork, throughout the interface of the Simplified Chinese edition of *Octopath Traveler*. The writer singled out how the lettering looked at small sizes on a small screen and noted that Chinese offers fewer typeface choices and a narrower range of styles than English or Japanese. [[16](#ref-16)]

The Chinese technology publication ifanr (愛範児) republished the same essay with permission. 微梨 also looked at mobile games, pointing out places where faces designed for headings turned up in extended passages of text and on controls. [[17](#ref-17)]

### What happens when you shrink a bold headline?

In a separate Gcores article, 微梨 examined *Zenless Zone Zero*. The Chinese counterpart to Japanese Gothic is known as Hei (黒体／黑体). 微梨 observed that the game used an extra-bold Hei face designed for headlines in all sorts of places. At body text sizes, the gaps between strokes could close up, making individual characters hard to distinguish. [[18](#ref-18)]

Think of a character as densely packed as 曜. You might see it once in a large heading. Now imagine reading it among dozens of other characters appearing one after another in a dialogue box. The weight of the type stays the same, but the effort it takes to read can change.

A Japanese reader playing a game from abroad and a Chinese reader playing a game from Japan can have the same experience. When the shapes look unfamiliar or the lettering strikes the wrong note for the scene, you notice the font before you hear the line.

***

## 5. Choosing fonts and testing them in the game

### Check which region’s glyphs appear

Choose the Japanese version for Japanese and the Simplified Chinese version for Simplified Chinese. For Traditional Chinese, decide whether you’re targeting Taiwan or Hong Kong. Using regional versions of one family helps the game keep its visual identity when players switch languages.

Set the fallback order for each language, too. Even if just one character needs a fallback in Japanese, searching a Chinese font first can produce the mix of glyphs described in Section 2. [[1](#ref-1)][[7](#ref-7)]

Needle suggests comparing these six characters. [[1](#ref-1)]

刃直海角骨入

Paste that line into a test screen, switch languages, and ask readers of each language to take a look. If something stands out, record the screen, the character, and what looked different. Then go back to actual dialogue. Check the punctuation and, in Japanese, how the kanji and kana look together.

### Compare voices in the same scene

To build a shortlist, start with type families that play similar roles. In Chinese, faces with contrasting stroke widths and decorative stroke endings are called Song (宋体) or Ming (明体). [[4](#ref-4)] Song or Ming and Hei roughly parallel serif and sans serif in Latin typography. The table offers starting points for the qualities you want to carry over from the original.

| Feel of the original | Japanese options | Chinese options |
| --- | --- | --- |
| Weighty and old-fashioned | Mincho (明朝体) | Song (宋体) or Ming (明体) |
| Clean and contemporary | Gothic (ゴシック体) | Hei (黑体) |
| Friendly, like a child’s handwriting | Handwriting or rounded Gothic (丸ゴシック) | Handwriting |
| Lettering that blends into pixel art | Pixel fonts | Pixel fonts |

Take a scene where someone asks for directions in an old castle. Show the same line in two fonts and ask two separate questions. Which one feels more old-fashioned? Which would you want to keep reading for the rest of the conversation? If the answers differ, you might use one face for chapter headings and the other for dialogue. Make the final choice with readers of that language looking at the text at the size they’ll see when they play.

### Four things for the game planner to prepare

- **A font list for each language.** Record the regional version, which faces go in headings and body text, and the order in which the engine should try fallbacks.
- **An inventory of the characters the game uses.** Gather the characters and symbols in translated dialogue, place names, and character names. Check which ones need a fallback.
- **Screens for review.** Show large headings, several lines of dialogue, and small menu labels alongside the actual backgrounds and character art.
- **A review plan with readers of each language.** Decide who will check each screen. Ask separately about unfamiliar glyphs, difficulty reading the text, and anything that feels out of place in the game.

***

## A final thought

Some of the artwork players see most often in a game is the lettering. The picture of the castle disappears when the scene changes. The people you met there may speak to you again and again throughout the journey, each time in the same typeface.

Even a perfectly translated line can pull a player out of the game if a familiar character suddenly looks different from the form they usually see where they live. When you add a language, put a translated line back on screen beside the person who says it. Does it sound like them in that language? Choosing the words and choosing the typeface that gives them the game’s voice are both part of localization.

***

## References

<a id="ref-1"></a>1. [Your code displays Japanese wrong][1] — Needle, Heistak (accessed December 18, 2026, undated). Explains Han unification, the code point for 刃, six test characters, and how to select fonts by language.

[1]: https://heistak.github.io/your-code-displays-japanese-wrong/

<a id="ref-2"></a>2. [『その日本語、ちょっと違うよ』中国語フォントとの違いを見せる海外開発者向けページ　『例が秀逸』と話題][2] — 吉川大貴, ITmedia NEWS (October 29, 2021). Needle describes the display problems encountered in Japanese localizations and gives a personal estimate of their frequency.

[2]: https://www.itmedia.co.jp/news/article/2110/29/1211029136/

<a id="ref-3"></a>3. [Introducing Source Han Sans: An open source Pan-CJK typeface][3] — Caleb Belohlavek, Adobe Typekit Blog (July 15, 2014). Compares regional glyphs for 骨 and 曜.

[3]: https://blog.typekit.com/2014/07/15/introducing-source-han-sans/

<a id="ref-4"></a>4. [Requirements for Chinese Text Layout 中文排版需求][4] — W3C, W3C Group Note Draft (November 4, 2026). Covers regional punctuation conventions and the characteristics of Song, Ming, and Hei typefaces.

[4]: https://www.w3.org/TR/clreq/

<a id="ref-5"></a>5. [日本語組版処理の要件][5] — W3C, W3C Working Group Note (August 11, 2020). Section 3.1.1 of the Japanese edition explains how comma and period placement differs between vertical and horizontal text.

[5]: https://www.w3.org/TR/jlreq/

<a id="ref-6"></a>6. [Source Han Sans][6] — Adobe, GitHub (accessed December 18, 2026, undated). Includes regional fonts and the [license text](https://github.com/adobe-fonts/source-han-sans/blob/release/LICENSE.txt).

[6]: https://github.com/adobe-fonts/source-han-sans

<a id="ref-7"></a>7. [Issue using the TMPro fallback system to render Chinese or Japanese w/ specific fonts][7] — mikest, Unity Discussions (April 19, 2021). A developer reports seeing a mix of Japanese and Chinese fonts.

[7]: https://discussions.unity.com/t/issue-using-the-tmpro-fallback-system-to-render-chinese-or-japanese-w-specific-fonts/837526

<a id="ref-8"></a>8. [Text component generates chinese text fine but Text Mesh Pro is only white boxes][8] — Stephan_B, Unity Discussions (reply dated July 11, 2022). Explains the platform-specific fallback lists in Unity’s legacy text system.

[8]: https://discussions.unity.com/t/text-component-generates-chinese-text-fine-but-text-mesh-pro-is-only-white-boxes/887210

<a id="ref-9"></a>9. [フォールバックフォント][9] — Unity, Unity Manual (accessed December 18, 2026, undated). Describes how UI Toolkit looks for fallback fonts and uses system fonts.

[9]: https://docs.unity3d.com/ja/current/Manual/UIE-fallback-font.html

<a id="ref-10"></a>10. [MS Gothic font family][10] — Microsoft, Microsoft Learn (updated August 8, 2025). Credits Ricoh with the design and describes the font’s use in Windows 3.1.

[10]: https://learn.microsoft.com/typography/font-list/ms-gothic

<a id="ref-11"></a>11. [Font redistribution FAQ][11] — Microsoft, Microsoft Learn (updated November 19, 2024). Covers redistribution of fonts supplied with Windows and their use in games.

[11]: https://learn.microsoft.com/typography/fonts/font-faq

<a id="ref-12"></a>12. [Japanese game developers face ridiculously high font license fees following US acquisition of major domestic provider. Live-service games to take the biggest blow][12] — Amber V, AUTOMATON WEST (December 1, 2025). Compares the availability and production costs of English and Japanese fonts.

[12]: https://automaton-media.com/en/news/japanese-game-developers-face-ridiculously-high-font-license-fees-following-us-acquisition-of-major-domestic-provider-live-service-games-to-take-the-biggest-blow/

<a id="ref-13"></a>13. [多数ゲームに用いられる有名フォントサービス『LETS』の“迷走”、親会社の経営事情も原因か。揺らぐフォント大手の“その場しのぎ”][13] — Hideaki Fujiwara, AUTOMATON (December 11, 2025). Reports on pricing changes for embedding fonts in games.

[13]: https://automaton-media.com/articles/newsjp/monotype-fontworks-lets-20251211-370495/

<a id="ref-14"></a>14. [ゲーム日本語化の『フォント選び』について翻訳者たちが語る。『Hollow Knight』は古風に、『Blasphemous』は荘厳に][14] — Sayoko Narita, AUTOMATON (August 27, 2021). Discusses the fonts used in Japanese localizations and the thinking behind those choices.

[14]: https://automaton-media.com/articles/newsjp/20210827-173898/

<a id="ref-15"></a>15. [How game developers pick their fonts][15] — Lauren Morton, PC Gamer (September 8, 2021). Describes how a localizer used screenshots with translated text to narrow down font choices.

[15]: https://www.pcgamer.com/how-game-developers-pick-their-fonts/

<a id="ref-16"></a>16. [从《塞尔达传说》到《动物森友会》：在游戏里使用综艺体是否搞错了什么？][16] — 微梨, 机核 Gcores (April 2, 2020). Examines dialogue and menu typography in Chinese localizations and the range of Chinese fonts available.

[16]: https://www.gcores.com/articles/121967

<a id="ref-17"></a>17. [从塞尔达到动森，游戏中使用的中文字体有什么问题？][17] — 微梨, 愛範児 ifanr (accessed December 18, 2026, undated). Reprinted with permission from 3type. Discusses the use of display faces for body text and interface elements in mobile games.

[17]: https://www.ifanr.com/1321681

<a id="ref-18"></a>18. [《绝区零》UI字体速评：粗可不一定就爽啊！][18] — 微梨, 机核 Gcores (July 5, 2024). Examines the effect of an extra-bold Hei typeface on spacing within characters and legibility at small sizes.

[18]: https://www.gcores.com/articles/184502

----

This blog is produced with the assistance of four AIs: Perplexity, Claude, ChatGPT, and Meta Muse. Except for quoted images, this document is provided under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
