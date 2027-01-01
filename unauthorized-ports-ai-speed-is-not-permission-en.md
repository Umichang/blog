---
lang: en-US
description: "Cases involving Tekken 6, GG Aleste 3, and Alundra show why a port’s release can affect rights, unannounced projects, and the demos players get to try."
category: law-ip-fanworks
difficulty: yellow
---

# When AI Speeds Up Unauthorized Ports: Does Being Able to Make One Quickly Justify Releasing It?

[日本語](unauthorized-ports-ai-speed-is-not-permission.md) ｜ English ｜ [Português (Brasil)](unauthorized-ports-ai-speed-is-not-permission-pt-br.md)

> This English edition was translated from the Japanese original using DeepL and then rewritten with ChatGPT Work. It is based on the Japanese version revised on January 1, 2027, and the information is current as of that date. This blog primarily presents practical work and case studies for game planners.

## Introduction

A game you used to play now runs on your PC. Remember the friend who used to sit next to you as you battled it out? Now you can play each other from miles apart. It makes you want to see if you can still pull off that one move. And it’s hard not to marvel at the skill it took to make the game look and feel the same on hardware that works so differently from the original console.

In Japanese, *katte ishoku* refers to porting a game without the rights holder’s permission. For convenience, we’ll use **unauthorized port** to cover both bringing an existing game to another platform and remaking it there without permission. Ports and remakes involve different kinds of work. Our focus here is where releasing either can bring creators into conflict with rights holders.

The choices open to everyone involved change between the moment a creator shows footage and the day anyone can play the game. Imagine a team working on a port it has yet to announce. What conversations might start when the team learns that fans have released their own version?

For game planners, the people who develop game concepts and write design specifications in Japan, and for players, three questions stand out. Drawing on what was known as of January 1, 2027, this article follows all three. **Does being able to make a port quickly justify releasing it? Is it enough to leave out the game itself? What might that port bring to a halt behind the scenes?**

***

## What changed between the fall of 2026 and year’s end?

On October 15, 2026, Lewis Parker of the US gaming outlet Kotaku reported that people were rapidly taking up AI tools to port games to web browsers and other platforms. Takedown requests were piling up at GitHub, where developers share code. Luke Dicken, former head of AI at Take-Two Interactive, told Kotaku that developers and publishers needed to take the shift seriously. [[1](#ref-1)][[2](#ref-2)]

One example was *Slay the Spire 2*. Its developer, Mega Crit, filed a takedown request under the US Digital Millennium Copyright Act (DMCA), alleging that the material included source code the studio had never made public. GitHub processed the notice dated October 6, 2026, the following day, October 7. [[1](#ref-1)][[3](#ref-3)]

That same month, people who study how games work lost a gathering place. Turning a compiled game program back into code that people can more easily read is called decompilation. Since 2024, decomp.dev had given contributors a place to share their progress game by game. [[4](#ref-4)]

In announcing the closure, the site’s operators acknowledged that AI could speed up the work considerably with the right instructions and human review. What had broken down, they explained, was the community aspect of decompilation. [[4](#ref-4)]

If you’re waiting for a project to finish, a sudden jump in progress can be great news. For some contributors, though, the pleasure may have been in picking up a tricky problem where someone else left off and working through it a little at a time. The same shortcut that brings the day you can play closer also cuts down the time people spend working together.

We covered a separate development involving a leaked build in [Why the Leaked GTA6 Build Made Its Way to PC](gta6-leaked-build-unofficial-pc-port-countermeasures.md) (in Japanese).

Several other cases from the closing months of the year shed light on the decision to release a port, even where AI’s role is unknown. Let’s start with a project that asked players to supply the game data themselves.

***

## Is it enough to leave out the game itself?

*Tekken6 Native Online* let players run the Xbox 360 version of *Tekken 6* natively on Windows, with online lobbies and ranked matches added. Ekspym and yuzinator built it on another developer’s project, *Tekken 6 Recomp*. Players had to supply the game data themselves. [[5](#ref-5)]

One term you’ll hear in connection with ports like this is *recompilation*, converting code again so it can run on the target platform. The idea was to distribute just what the port developers supplied so people who owned the original could play it. The question became what, exactly, was in that package.

On December 4, 2026 (Japan time), the developers announced they were taking the port down after receiving a notice from Bandai Namco Entertainment. GitHub published a supplement to the original notice dated October 23, 2026. The table summarizes **the rights holder’s allegations** in that document. These are not court findings. [[5](#ref-5)][[6](#ref-6)]

| What the package allegedly contained | What the notice claimed |
| --- | --- |
| Images of rank emblems | More than 80 images depicted emblems representing ranks in the game. |
| Graphics programs | A file contained programs used to render graphics in the Xbox 360 version. |
| A tool to decrypt the executable | The tool could remove the encryption protecting the game’s executable file. |
| Code that modified the converted program | The code replaced parts of the converted game’s logic and also called functions in the original game directly. |

The notice also cited Section 1201 of US copyright law, which addresses circumvention of technological protections. GitHub took action across a network of 46 repositories, places where developers store code and other files. It first notified some or all of the owners of their opportunity to make changes. [[6](#ref-6)]

Even a tiny emblem showing a player’s skill in ranked matches is a familiar piece of artwork to anyone who plays. If you ship it alongside the software that makes the port work, you need to know where that image came from. Knowing who supplies the game data still leaves two questions open. Where did each asset in the package come from, and what do the tools do?

### How RimWorld spelled out the limits in advance

Ludeon Studios, the developer of *RimWorld*, requested the removal of a repository that made decompiled code public. What stands out is that the studio quoted its own terms explaining when it permits decompilation. [[7](#ref-7)]

In short, you can decompile the game to learn how it works or to make mods that change how it plays. You can’t distribute the extracted material on its own. GitHub found insufficient information to act on the circumvention claim and processed the notice on the basis of the copyright infringement allegation. [[7](#ref-7)]

Anyone curious about the game can read up front how far they can go. Before sharing a mod, they can check whether they’ve bundled anything extracted from the game. Specific guidance from a rights holder can help fans see what they’re free to make.

***

## What might a port bring to a halt?

What would *GG Aleste 3*, a Game Gear title included in M2’s *Aleste Collection*, be like on the Mega Drive? A team of fans ported it to that console. When footage surfaced in September 2026, M2 president Naoki Horii (堀井直樹) spoke up. The video was later made private. [[8](#ref-8)]

Replying to WarpZone, the Brazilian gaming outlet that covered the port, Horii revealed that M2 had been exploring new possibilities for the game. He asked for help stopping the work from proceeding without permission. [[9](#ref-9)]

<blockquote class="twitter-tweet" data-dnt="true"><p lang="ja" dir="ltr">私はそのゲームを作ったエムツーの代表で、このゲームの権利者です。我々はこのゲームの新たな展開ができないか？と楽しい雑談やしんどい議論を進めていました。 ファンメイドが世にでると、そういう展開は不可能になります。許可無く進めるのを止めてほしいので手伝ってくれませんか？</p>&mdash; ほりい なおき (@hor11) <a href="https://x.com/hor11/status/2100107088664162369">2026年9月16日</a></blockquote>

“I head M2, the company that made the game, and I hold the rights to it. We’d been having some fun, casual conversations and some tough debates about where else we could take this game. Once a fan-made version is out there, those possibilities disappear. I’d like them to stop going ahead without permission. Could you help me?”

Later that day, Horii said he would look for common ground. [[10](#ref-10)]

<blockquote class="twitter-tweet" data-dnt="true"><p lang="ja" dir="ltr">極めて困難な話だと思いますが落とし所はさがします。</p>&mdash; ほりい なおき (@hor11) <a href="https://x.com/hor11/status/2100186876875526512">2026年9月16日</a></blockquote>
<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

“I think this will be extremely difficult, but I’ll look for a compromise.”

In a September 17, 2026, update, WarpZone clarified that M2’s concern was distribution without permission, whether the port was free or sold. It drew a distinction between attempting the port and sharing it afterward. There was also no confirmation that the team had planned to sell it. [[11](#ref-11)]

Horii said finding a compromise would be extremely difficult and might take years even if it worked out. No agreement has been announced. Even after the footage disappeared from public view, the people involved still had decisions to work through together. [[11](#ref-11)]

### A project that ended before it went public

On November 24, 2026, Arika executive vice president Ichiro Mihara (三原一郎) made clear that he was not rejecting recompilation itself or emulators, which reproduce the behavior of another device. He drew a distinction between what technology makes possible and what the rights involved allow. [[12](#ref-12)]

In another post that day, Mihara explained that an official port requires checking the rights to each third-party software component and middleware package built into the game. He also described a cancellation he had experienced firsthand. He said an unauthorized port led to the cancellation of an official release of *Druaga Online*, a game Arika helped develop. When that happens, he added, people looking forward to the official version lose their chance to play it, too. He challenged the idea that you can tell whether anyone suffered a loss just by seeing that a game isn’t currently on sale. He gave no details about the timing, the port itself, or the events leading up to the cancellation. [[13](#ref-13)]

Horii was concerned about what might happen to future plans. Mihara described a cancellation he had lived through. Together, their accounts show how little a game’s availability in stores today can tell us about those plans.

Suppose you’re planning a port of an older game. You ask whether you can reuse the music, track down people familiar with the original development environment, and estimate how long a prototype will take. While those conversations are underway, fans searching for news will find no announcement. The work that determines whether a project can go ahead may already be in full swing.

We’ve also looked at what an official remake should preserve and what it should change in [the design of remasters and remakes](game-remaster-remake-design-philosophy.md) (in Japanese). From the outside, it’s hard even to count the projects still weighing those options.

### A chance to release a demo and hear from players

In a Game*Spark interview published on December 30, 2026, Horii said he had thought about sharing games while they were being made and letting people play along the way. Now that someone could use AI to analyze an online demo, he said, that was no longer something he could talk about so lightly. [[14](#ref-14)]

If players can try a level while you’re still tuning it, they can tell you where they got lost and which enemies stood out while there’s still time to make changes. Holding back the demo costs fans a chance to play early and developers a chance to hear what they thought.

***

## Beyond fan projects: Alundra nearly went on sale

On December 19, 2026, a Steam page for *Alundra* appeared with a release date of December 30. It initially listed “Matrix Software” as both developer and publisher. Both credits later changed to “Kaeru Interactive.” [[15](#ref-15)][[16](#ref-16)]

Matrix developed the original *Alundra*, which Sony Computer Entertainment, now Sony Interactive Entertainment (SIE), published in 1997. [[15](#ref-15)] A longtime player seeing “Matrix Software” on the store page could easily have assumed that the original studio was behind the PC version.

On December 21, 2026, Matrix announced that it had no involvement whatsoever in the Steam version and reported the matter to SIE. [[15](#ref-15)]

On December 22, Kaeru Interactive denied intending to impersonate Matrix. It argued that Sony did not own the game, citing, among other things, expired trademark registrations in the US and Europe. On December 23, it announced an indefinite delay and said it would cancel the project and remove the page if Sony wished. [[16](#ref-16)][[17](#ref-17)]

It’s worth separating what players saw in the store from what the parties said about ownership. Kaeru’s argument about trademarks can’t tell us whether it had permission to release a game using the original code and artwork. We could not verify an official position from SIE.

In a response published by Game*Spark on December 29, 2026, Matrix said it considered porting a game without the rights holder’s permission a very serious problem. It had received numerous inquiries from fans and business partners. Matrix also said it had not contacted Valve, which runs Steam, directly because SIE held the rights to the game. [[16](#ref-16)]

For a game planner, the key point is that the company fielding the first calls about a name on a store page may be different from the company that can act as the rights holder. The developer can say whether it made this version. To find out who has permission to sell it and in which territories, you’ll need to ask the company managing the rights.

Store operators have a role to play well before release. Players look at the developer credit for clues that a rerelease is official. How does the store verify the name? Where can a company report the use of its name? What will the listing show while the store investigates? As soon as a release date appears, people start making plans around it.

***

## Fan projects and official releases clashed long before AI

In May 2020, after someone distributed installation files for an unofficial PC version of *Super Mario 64*, Nintendo of America filed a DMCA takedown request with Google. Fans had reportedly finished decompiling the original program the previous year. [[18](#ref-18)]

In August 2016, fans released *AM2R*, a remake of *Metroid II*, for free. They took it down at Nintendo’s request. Nintendo expressed appreciation for fans’ enthusiasm and explained that it had to protect its intellectual property. [[19](#ref-19)][[20](#ref-20)] The following year brought the announcement of *Metroid: Samus Returns*, an official remake of the same game. [[21](#ref-21)]

Sometimes the people behind a game are already working on another way to bring it back just as fans are longing to play it again. When *AM2R* came out, fans could hardly have known what Nintendo would announce the following year. The sequence of events alone can’t tell us exactly why Nintendo requested the takedown.

Here’s what the public saw in five cases involving ports or remakes and how the companies responded. “None reported” means the sources cited here did not report any use of AI.

| When | Game | What happened | AI involvement | Response from the rights holder or developer |
| --- | --- | --- | --- | --- |
| August 2016 | AM2R | Fans released an unofficial remake of *Metroid II* for free. | None reported | Nintendo requested its removal, and distribution ended. |
| May 2020 | Super Mario 64 | Files for an unofficial PC version circulated. | None reported | Nintendo of America filed a takedown request with Google. |
| September 2026 | GG Aleste 3 | Footage of a Mega Drive port went public and was later made private. | None reported | M2’s president raised concerns about unauthorized distribution and said he would seek a compromise. |
| October–December 2026 | Tekken 6 | The developers withdrew an unofficial PC port that required players to supply the game data. | None reported | Bandai Namco Entertainment filed a notice identifying what it alleged was in the package. |
| December 2026 | Alundra | A planned Steam release was postponed indefinitely. | Suspected but unconfirmed | Matrix denied involvement and reported the matter to SIE. |

***

## Three separate acts: analysis, modification, and distribution

This section gives a general overview of **Japanese copyright law**. The DMCA notices discussed earlier fall under a separate US legal framework. We’re making no judgment about the legality of any individual case.

You study how a favorite game works. You modify it to run on another device. Then you want other fans to play it, too. To the person doing the work, it all feels like one continuous project. Along the way, though, both the way you use the original work and who receives the result change.

### Analysis

Question 12 in guidance from Japan’s Agency for Cultural Affairs covers reverse engineering, the process of examining a finished program to learn how it works. Using a program for research and analysis with no intent to enjoy or benefit from its functions may fall under Article 30-4 of Japan’s Copyright Act. The provision applies only to the extent necessary for that purpose and excludes uses that unreasonably harm the copyright holder’s interests. Check the terms of use as well. [[22](#ref-22)]

### Modification

Now you use what you learned to make a playable game. Take another look at which parts of the original creative work you’ve used, including code, images, and music, and why you made the new version. What the law allows for research doesn’t automatically extend to a finished product intended for play. [[22](#ref-22)]

In its coverage of *Tekken 6*, AUTOMATON WEST explained that making a game playable on a different platform without permission could infringe the **rights of translation and adaptation**, which cover changes to the original work. [[5](#ref-5)]

### Distribution

Making the finished game available for download raises questions about the **right of reproduction**, which covers making copies, and the **right of public transmission**, which covers sending a work to the public over the internet or by other means. [[22](#ref-22)] As the *Tekken 6* notice illustrates, even when players supply the game data, the contents of the files you send them still matter.

![Analysis concerns the purpose and scope of use. Modification raises questions about the original expression and the purpose of the finished work. Distribution lets others play. Being allowed to analyze a game does not automatically mean being allowed to release it.](image/unauthorized-ports-analysis-creation-distribution-en.webp)

For more on keeping games playable for future generations, see [the debate over game preservation](game-preservation-playable-archives-and-live-service-limits.md) (in Japanese). For copyright in AI-generated material itself, see [generative AI and copyright in the game industry](generative-ai-copyright-game-industry-guide.md) (in Japanese).

***

## Developers and players bear the costs of protection

When you launch a game you bought, it may check whether you’re entitled to play. Technology that controls how people use or copy software is called digital rights management (DRM). Dicken warned that more intrusive DRM and platform-wide measures could put consumers at a disadvantage. Emilio Coppola, executive director of Godot Engine, said many developers worry about copycats when considering early access, which lets people play games still in development. [[2](#ref-2)]

Developers also face pressure over what to show before release. In October 2026, reports emerged of developers in Japan and elsewhere receiving emails demanding payment or items under threat of releasing a clone of their upcoming game first. Some emails included videos apparently generated with AI from publicly available footage. Producing a video is one thing. Having a finished game ready to sell is another. [[23](#ref-23)][[24](#ref-24)]

Even a bluff takes time to investigate. The team has to decide whether to release its next video as planned. Meanwhile, players are waiting for a demo, and developers are waiting for feedback they can use to refine the game.

***

## Four things game planners can prepare

### 1. Publish your policy on ports and preservation and tell people whom to contact

When someone gets an older title running on another device and wants to share it, whom can they ask? Give them a way to tell you the title, the target device, and whether they want to share footage or an executable file. Even before you announce your own plans, you can explain which inquiries you’ll take and whether fans can release anything while discussions are underway.

### 2. Give analysis, modification, and distribution separate entries in your fan guidelines

Follow *RimWorld*’s example. Set out what people can do to learn or make mods alongside any restrictions on distributing extracted code. If the rules differ for footage, images, and programs, give examples for each. When working out the wording with your legal team, see [designing guidelines for fan activities](game-streaming-fan-creation-guideline-design.md) (in Japanese).

### 3. Decide how much to share in demos and development footage

To keep the kind of exchange Horii described possible during development, start with what you want to learn. Players need hands-on time to judge how the controls feel. For feedback on how easy the screen is to read, footage may do the job. Agree on what to include in the demo, when to release it, and who will handle questions afterward.

### 4. Agree on first steps if someone finds a threatening email or an unauthorized store page

Don’t comply with demands in a threatening email or open attachments. [[23](#ref-23)] Save the original message and the date and time it arrived. For a store page, record the URL, the names on display, and when you saw them. Pass the information to the person in charge and your legal team. As *Alundra* illustrates, credits can change. If your company owns the rights, find out in advance where to file a complaint with the store. If you developed the game under contract, identify the person who handles rights at the company that hired you. Decide who will answer questions from fans and business partners about your involvement.

***

## Closing thoughts

Does being able to make a port quickly justify releasing it? Speed changes how long the work takes. What you can release depends on the rights to the material you used and the terms of the permission you have.

Is it enough to leave out the game itself? Even a single rank emblem raises the question of whose work you’re sharing and what you’re passing along.

What might a port bring to a halt behind the scenes? An official port that’s still under wraps, perhaps. Or a plan to let people try the next game while it’s still in development.

There’s a simple wish behind all this. You want to play a game you remember on the hardware you have today. AI could help make that happen by speeding up rereleases and preservation efforts undertaken with the rights holder’s permission. If we get the game running sooner, let’s use the time we’ve saved before release to talk about what we need to check, and with whom, so we can keep playing it in the years ahead.

***

## References

<a id="ref-1"></a>1. [AI Vibe-Coding Just Hit The Video Game Industry Like An Avalanche][1] — Lewis Parker, Kotaku (October 15, 2026).

[1]: https://kotaku.com/ai-vibe-coding-just-hit-the-video-game-industry-like-an-avalanche-2000746366

<a id="ref-2"></a>2. [AIによるゲームの“勝手移植”に『開発者・パブリッシャーは真剣に向き合う必要がある』ロックスター親会社テイクツー元AI責任者が指摘―国内では『鉄拳6』勝手移植に批判の声も][2] — 松本鹿介, Game*Spark (October 19, 2026). In Japanese. Covers Kotaku’s interviews.

[2]: https://www.gamespark.jp/article/2026/10/19/173796.html

<a id="ref-3"></a>3. [2026-10-06-slay-the-spire.md][3] — Mega Crit, GitHub (October 6, 2026). Notice summarized in the text.

[3]: https://github.com/github/dmca/blob/master/2026/10/2026-10-06-slay-the-spire.md

<a id="ref-4"></a>4. [Video Game Decomp Hub Closes Due To AI: ‘The Community Aspect Of Decompilation Has Been Broken’][4] — Zack Kotzer, Kotaku (October 18, 2026).

[4]: https://kotaku.com/video-game-decomp-hub-closes-due-to-ai-the-community-aspect-of-decompilation-has-been-broken-2000747302

<a id="ref-5"></a>5. [Tekken 6 unofficial PC port taken down following request from Bandai Namco Entertainment. Creators “not taking any chances”][5] — Carlos "Zoto" Zotomayor, AUTOMATON WEST (December 4, 2026). For the date in Japan, see also [物議を醸した『鉄拳6』の非公式PC移植版、バンダイナムコからの求めに応じ消滅。『リスクを冒したくない』として“撤退宣言”](https://automaton-media.com/articles/newsjp/20261204-482713/) — Kosuke Takenaka, AUTOMATON (December 4, 2026). In Japanese.

[5]: https://automaton-media.com/en/news/tekken-6-unofficial-pc-port-taken-down-following-request-from-bandai-namco-entertainment-creators-not-taking-any-chances/

<a id="ref-6"></a>6. [2026-12-03-bandai-namco-2.md][6] — Bandai Namco Entertainment, GitHub (December 3, 2026). Notice summarized in the text.

[6]: https://github.com/github/dmca/blob/master/2026/12/2026-12-03-bandai-namco-2.md

<a id="ref-7"></a>7. [2026-10-12-rimworldgame.md][7] — Ludeon Studios, GitHub (October 12, 2026). Notice summarized in the text.

[7]: https://github.com/github/dmca/blob/master/2026/10/2026-10-12-rimworldgame.md

<a id="ref-8"></a>8. [GG Aleste 3 Mega Drive Fan Port Video Removed Following Social Media Intervention From M2 Rep][8] — Kris Moyse, Time Extension (September 15, 2026). Updated September 16, 2026. Covers the video being made private and the status of comments from the fan team.

[8]: https://www.timeextension.com/news/2026/09/gg-aleste-3-mega-drive-fan-port-video-removed-following-social-media-intervention-from-m2-rep

<a id="ref-9"></a>9. [私はそのゲームを作ったエムツーの代表で、このゲームの権利者です。][9] — Naoki Horii (堀井直樹), X (September 16, 2026 Japan time). In Japanese. English translation of the embedded post by this blog.

[9]: https://x.com/hor11/status/2100107088664162369

<a id="ref-10"></a>10. [極めて困難な話だと思いますが落とし所はさがします。][10] — Naoki Horii (堀井直樹), X (September 16, 2026 Japan time). In Japanese. English translation of the embedded post by this blog.

[10]: https://x.com/hor11/status/2100186876875526512

<a id="ref-11"></a>11. [GG Aleste 3 no Mega Drive, dono dos direitos pede que port de fãs não seja distribuído sem autorização][11] — Cleber Marques, WarpZone (September 16, 2026). In Portuguese. The article summarizes the September 17, 2026, update.

[11]: https://warpzone.me/gg-aleste-3-no-mega-drive-dono-dos-direitos-pede-ajuda-da-warpzone-para-parar-port-feito-por-fas/

<a id="ref-12"></a>12. [Post on X][12] — Ichiro Mihara (三原一郎), X (November 24, 2026, 5:09 p.m. JST). In Japanese.

[12]: https://x.com/miharasan/status/2125139640139268247

<a id="ref-13"></a>13. [Post on X][13] — Ichiro Mihara (三原一郎), X (November 24, 2026, 7:02 p.m. JST). In Japanese.

[13]: https://x.com/miharasan/status/2125168056901243258

<a id="ref-14"></a>14. [『アレスタブランチ』『フィーバロン学園』『もののけ忍法帖』はどうなってる？ エムツー堀井直樹氏に直撃【インタビュー後編】][14] — G.Suzuki, Game*Spark (December 30, 2026). In Japanese.

[14]: https://www.gamespark.jp/article/2026/12/30/176633.html

<a id="ref-15"></a>15. [Original Alundra devs threaten to take action over illegitimate PC port; Store page publishers say they will cancel the release if Sony requests it][15] — Akira Sada, AUTOMATON WEST (December 23, 2026).

[15]: https://automaton-media.com/en/news/original-alundra-devs-threaten-to-take-action-over-illegitimate-pc-port-store-page-publishers-say-they-will-cancel-the-release-if-sony-requests-it/

<a id="ref-16"></a>16. [Steam無断移植版『アランドラ』は『非常に遺憾』―開発元マトリックスが回答、ファンや取引先の問い合わせも多数][16] — Game*Spark (December 29, 2026). In Japanese.

[16]: https://www.gamespark.jp/article/2026/12/29/176606.html

<a id="ref-17"></a>17. [無許可移植が疑われるSteam版『アランドラ』配信が無期延期へ。『ソニー様がご希望であれば、プロジェクトを中止しページを直ちに取り下げます』…ちょっと上から目線？][17] — ずんこ。, Game*Spark (December 23, 2026). In Japanese. Edited by 重田雄一.

[17]: https://www.gamespark.jp/article/2026/12/23/176446.html

<a id="ref-18"></a>18. [任天堂が“PC版『スーパーマリオ64』”に対し削除要請。8K解像度とレイトレ対応の無断移植配布『マリオ64』][18] — Taijiro Yamanaka, AUTOMATON (May 9, 2020). In Japanese.

[18]: https://automaton-media.com/articles/newsjp/20200509-123780/

<a id="ref-19"></a>19. [非公式『メトロイド2』リメイクが公開中止へ。任天堂のIP戦略を悩ませる“熱烈すぎる”ファンメイド][19] — Ayuo Kawase, AUTOMATON (August 12, 2016). In Japanese. Reports Nintendo’s response to Polygon.

[19]: https://automaton-media.com/articles/newsjp/metroid2-unofficial-remake-was-taken-down-by-nintendo/

<a id="ref-20"></a>20. [Nintendo issues DMCA notice against that really good Metroid II fan remake][20] — Andy Chalk, PC Gamer (August 9, 2016).

[20]: https://www.pcgamer.com/nintendo-issues-dmca-notice-against-that-really-good-metroid-ii-fan-remake

<a id="ref-21"></a>21. [『メトロイド2』をフルリメイクする『メトロイド サムスリターンズ』3DS向けに発表。懐かしの横スクロールに][21] — Ayuo Kawase, AUTOMATON (June 14, 2017). In Japanese.

[21]: https://automaton-media.com/articles/newsjp/20170614-48786/

<a id="ref-22"></a>22. [デジタル化・ネットワーク化の進展に対応した柔軟な権利制限規定に関する基本的な考え方][22] — Copyright Division, Agency for Cultural Affairs, Japan (October 24, 2019). In Japanese. See questions 5–9 and 12 and the discussion of Article 30-4.

[22]: https://www.bunka.go.jp/seisaku/chosakuken/hokaisei/h30_hokaisei/pdf/r1406693_17.pdf

<a id="ref-23"></a>23. [『クローンゲームを先に発売されたくなければ3万円払え』との“ゲーム開発者脅迫メール”が相次ぐ。たぶんハッタリ。だけど悪質][23] — Hiroyuki Furukawa, AUTOMATON (October 2, 2026). In Japanese.

[23]: https://automaton-media.com/articles/newsjp/20261002-471454/

<a id="ref-24"></a>24. [『200ドル相当を払わなければクローンゲームを先に公開する』―日本のインディーSRPG開発者にもAI模倣作を先に出すとちらつかせる脅迫メールが届く…][24] — 稲川ゆき, Game*Spark (October 19, 2026). In Japanese.

[24]: https://www.gamespark.jp/article/2026/10/19/173774.html

----

This blog is produced with the assistance of four AIs: Perplexity, Claude, ChatGPT, and Meta Muse. Except for quoted images, this document is provided under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
