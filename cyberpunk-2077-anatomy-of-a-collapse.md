---
description: "『Cyberpunk 2077』の機種別の品質差が発売後の混乱を招いた経緯と、修正、アニメ、拡張、新機種展開を通じてプレイヤーが戻るまでをたどる。"
category: spec-quality-judgment
difficulty: green
---

# Cyberpunk 2077は、なぜ崩れ、どう立て直したのか――発売の失敗から5年の回復まで

> 2026年12月2日改版：記事全体を全面的に書き直し、最新の情報に更新しました。内容の変更はGitの履歴から追えます。

2020年12月10日、巨大都市ナイトシティを歩くRPG『Cyberpunk 2077』が発売された。先行して高性能なPCで遊んだRPG Siteは、不具合を指摘しながらも、都市の作り込みや物語を評価して9点を付けた。同じ媒体が発売後に家庭用ゲーム機版について書いた追記には、動作の重さや、繰り返しゲームが強制終了したことが並ぶ。同じ都市を訪れるゲームが、手元の機種によって違う体験になっていた。[[1](#ref-1)][[2](#ref-2)]

![『Cyberpunk 2077』のゲーム中スクリーンショット](image/cyberpunk-2077-steam-screenshot.webp)
*画像引用: [Steam - Cyberpunk 2077](https://store.steampowered.com/app/1091500/Cyberpunk_2077/)（公式ストア掲載スクリーンショット, © CD PROJEKT S.A.。本文中の作品紹介・実ゲーム画面の説明に必要な範囲で引用）*

発売から約半年後、いったん販売を止めたダウンロードストアに作品が戻る。さらにその翌年には、アニメを見た人がゲームの街へやって来る。何が崩れたのかを知るには、まず発売直後の一週間を見る必要がある。

***

## 発売から八日で、ストアから消えた

2020年12月、発売時の旧世代機、つまり一つ前の世代に当たるPS4とXbox Oneでは、場面によって画面の動きが大きく鈍った。Digital Foundryの計測を報じたVGCによれば、標準型のPS4では一部の場面で毎秒15コマまで落ちた。RPG Siteも家庭用ゲーム機で動作の重さや強制終了を報告している。街を走るときの滑らかさも、途中でゲームが落ちずに遊び続けられるかも、購入者にとっては作品の一部である。[[2](#ref-2)][[3](#ref-3)]

12月14日、CD PROJEKT REDは旧世代機版の状態について謝罪し、返金を希望する購入者に手続きを案内した。12月18日にはソニー・インタラクティブエンタテインメントがPlayStation Storeでのデジタル版の販売を停止し、同ストアの購入者で希望する人に全額返金を申し出た。同日の取引で親会社CD PROJEKTの株価は一時約2割下落したとReutersは報じた。販売停止に至るまでの告知と返金対応は、[プレイヤーと開発の危機コミュニケーション](player-developer-communication-crisis-response.md)で詳しく扱っている。[[4](#ref-4)][[5](#ref-5)][[6](#ref-6)]

***

## 発売日までに重なった判断

### 発表から、発売できる形を作るまで

2012年の制作発表から、話をさかのぼってみよう。Bloombergのジェイソン・シュライアーが2021年1月16日に報じた記事は、20人を超える現・元従業員への取材をもとに、本格開発は2016年後半に始まったと伝えた。2018年6月のE3で見せた実演用のデモについても、土台となる仕組みの実装が追いついておらず、見せるために組み立てた部分が大半だったと報じている。2019年に2020年4月の発売日が発表されたとき、取材に応じた開発者の中には、完成は2022年になると見込んでいた人もいた。[[7](#ref-7)][[8](#ref-8)]

2021年1月、これに対しスタジオ長のアダム・バドフスキは、E3のデモには開発中である旨を表示しており、発売の約2年前に目指す遊びを示すため、一部分を作り込んで見せたものだと説明した。また、取材対象は元従業員を含む約20人で、実名を明かしたのは1人だったとして、その証言を500人を超えるスタッフの大半の声として扱うことに異議を唱えた。[[8](#ref-8)]

### 延期を重ねても、対応機種は残った

2020年1月、発売予定日は4月16日から9月17日へ延びた。[[9](#ref-9)]6月には11月19日へ延期された。9月末には、不具合を詰めるため、週末の1日を加えた週6日勤務を義務づけたとBloombergが報じた。開発の終盤などに長時間勤務や休日出勤が続く状態をクランチという。バドフスキは社内メールで、この決定への反発は自分が引き受けると書き、報道の後には、追加の勤務にはすべて手当を支払うと説明した。10月には三度目の延期が発表され、発売日は12月10日となった。[[10](#ref-10)][[11](#ref-11)][[12](#ref-12)][[13](#ref-13)]

2020年10月の延期告知で、会社は機種ごとの動作調整と検証の複雑さを理由に挙げた。当時の次世代機、つまり新しく登場したPS5とXbox Series X｜Sでも遊べる計画だったが、発売時は旧世代機向けのゲームを新しい本体で動かす方式で、専用版は後から出ることになっていた。Bloombergは、技術者が旧世代機には負荷が重すぎると警告したものの、経営陣がその懸念を退けたと報じた。発売後の12月14日、経営陣は投資家向け説明で、標準型のPS4とXbox Oneにもっと時間が必要だという兆候を見過ごしたと認めた。動作の滑らかさや安定性を仕様として決める方法は、[ゲームの非機能要件](game-non-functional-requirements.md)を参照してほしい。[[7](#ref-7)][[13](#ref-13)][[14](#ref-14)]

### 最初のレビューで見えたのはPC版だった

2020年12月、最初のレビューが解禁された時点で、メディアに先行提供されていたレビューコード、つまり評価用にゲームを受け取るためのコードはPC版のものだった。WIREDによれば、先行レビューで動画を使う場合も、レビュアーが自分で録画した映像は掲載できず、会社の提供映像に限られた。旧世代機の実機映像は出ず、購入前に機種ごとの違いを確かめられる材料は乏しかった。[[2](#ref-2)][[15](#ref-15)]

12月14日の投資家向け説明では、共同CEOのマルチン・イヴィンスキが、家庭用ゲーム機の映像は一部公開したものの、旧世代機の映像は公開しなかったと説明した。旧世代機版をぎりぎりまで修正していたため、レビュアーへの提供が発売前日となり、十分な検証時間を確保できなかったという。RPG Siteも、家庭用ゲーム機版を受け取ったのは最初の解禁後だったと記している。レビューコードをいつ、どこに出すかという別の事例は、[『No Man's Sky』の期待値管理](no-mans-sky-expectation-management-case-study.md)で扱っている。[[2](#ref-2)][[14](#ref-14)]

***

## 修正を重ね、遊び直すきっかけを作る

2021年1月13日、共同CEOのイヴィンスキは公式サイトで公開した動画で謝罪し、修正の見通しを示した。パッチとは、購入済みのゲームに配信する修正データである。会社はまず不具合と強制終了の修正を進め、無料の追加コンテンツや次世代機専用版についても、同じページで進み具合を知らせるとした。[[16](#ref-16)][[17](#ref-17)]

2021年6月21日、修正を重ねたデジタル版がPlayStation Storeに戻った。再開前の更新では、序盤の任務で進行に必要な人物の遺体に近づけなくなるなどの不具合も修正された。販売再開の告知では、標準型PS4では一部の問題が残るとされ、プレイにはPS4 ProかPS5が推奨された。ストアにも注意書きが掲載された。買えるようになった日にも、手持ちの本体でどんな体験になるかは、購入前に伝えるべき情報だった。[[18](#ref-18)][[19](#ref-19)]

2022年2月15日、パッチ1.5とともにPS5・Xbox Series X｜S専用版が出た。会社は、次世代機で60fpsを目指す性能モードとレイトレーシングモードを選べるようにしたことに加え、ゲームの進行を妨げる不具合の修正や、戦闘・操作に関わる変更を公式の更新一覧で公開した。次世代機専用やPC専用、家庭用ゲーム機専用の項目を分けて示すことで、すでに買った人も、自分の本体で何が変わるかを確かめられた。[[20](#ref-20)]

2022年9月6日にはパッチ1.6が配信され、アニメに登場する装備などがゲームに加わった。9月13日にNetflixで『サイバーパンク エッジランナーズ』が配信されると、新しく遊び始めた人と復帰した人を合わせ、連日100万人を超えたと会社は投資家に説明した。アニメの街を自分で歩けるようになったとき、ゲームには発売後に積み上げてきた修正も入っていた。[[21](#ref-21)][[22](#ref-22)][[23](#ref-23)]

2022年9月、会社は同じパッチ1.6を区切りに、PS4・Xbox One向けの新コンテンツや大きな改良を終え、以後の開発をPCと次世代機に集中すると案内した。旧世代機にも11月のパッチ1.61で進行やセーブデータ移行などの修正が届いた。主要な追加を終える時点と、不具合修正まで止まる時点には間があった。[[24](#ref-24)][[25](#ref-25)]

2023年9月21日、無料のUpdate 2.0がPC・PS5・Xbox Series X｜Sに配信された。技能の育て方や、車に乗ったままの戦闘、警察に追われる仕組みまで作り直された。9月26日には、別売りで新しい物語や地区を足す拡張『仮初めの自由（Phantom Liberty）』が同じ機種向けに発売された。会社は無料更新の変更点と、有料で加わる物語や対応機種をそれぞれ告知した。本編を持っている人は、拡張を買う前にも、遊びの仕組みがどう変わったかを確かめられた。[[26](#ref-26)][[27](#ref-27)]

2025年6月5日、Nintendo Switch 2の本体発売と同日に、本編と拡張を収めた『Ultimate Edition』が出た。公式発表は、セットに含まれる内容に加え、ジャイロ照準やマウス操作など新しい本体で使える機能も案内した。2020年には同時発売した機種の品質をそろえることが課題だった。約5年後には、更新を重ねた作品を新しい遊び方とともに別の機種へ届けられるようになっていた。[[28](#ref-28)]

***

## 売上と評判はどこまで戻ったか

![2020年12月の発売と販売停止から、ストア復帰、次世代機版、アニメ、Update 2.0と拡張、Nintendo Switch 2版、2026年7月の販売実績までを実際の経過時間に沿って示す年表。橙色の区間は拡張1,500万本突破の2026年7月を示す](image/cyberpunk-2077-recovery-timeline.webp)

出典：本文の参照をもとに作成

2020年末までに、本編は推計で1,370万本を超えた。発売時の混乱と、作品が大きな商売になったことは、同じ年に起きている。CD PROJEKTグループの2020年売上高は21億ズウォティ（約580億円）を超え、前年の4倍以上になった。会社は12月の本作発売を主な要因として挙げた。この記事の円換算は、各年の年間平均の仲値（三菱UFJ銀行公表）による。[[29](#ref-29)][[30](#ref-30)]

2022年9月には本編2,000万本を突破した。2023年はUpdate 2.0と拡張の発売がグループ業績を支え、連結売上高は12億3,000万ズウォティ（約410億円）、連結純利益は4億8,100万ズウォティ（約160億円）となった。2024年11月の発表では、本編が3,000万本に達し、拡張は800万本を超えた。2025年11月に本編3,500万本突破が発表され、2025年通期決算では拡張も1,000万本を超えたと報告された。同年のグループ売上高は8億6,700万ズウォティ（約350億円）で、会社は本編と拡張の継続販売などを主な要因に挙げている。[[31](#ref-31)][[32](#ref-32)][[33](#ref-33)][[34](#ref-34)][[35](#ref-35)]

2026年7月3日、公式アカウントは、単体販売と『Ultimate Edition』に含まれる分を合わせて本編が4,000万本に達したと発表した。会社は9月2日公表の上半期決算資料で、本編4,000万本超と、拡張の7月中の1,500万本突破を報告している。いずれも6月末の決算期を過ぎてからの実績である。同社は2026年8月、社名をCD PROJEKTから、スタジオと同じCD PROJEKT REDへ改めた。拡張は本編に追加して遊ぶ商品なので、それぞれの販売本数からプレイヤーの人数を割り出すことはできない。[[36](#ref-36)][[37](#ref-37)]

Steamでも、発売時と現在では評価の見え方が変わった。同社がSteamのデータをまとめた資料では、2020年12月に投稿されたレビューの約78％が好評だった。この割合は2021年3月に60％を割り込んだ後、持ち直し、2024年5月には95％に達した。2026年12月2日確認時点の公式ストアでは、英語の全期間レビューが89％好評で「非常に好評」、日本語の全期間レビューも85％好評で「非常に好評」である。発売月の集計と現在の言語別・全期間の集計は範囲が異なる。どちらもPC版の指標なので、PS4やXbox Oneで遊んだ人の評価はここからは読み取れない。[[38](#ref-38)][[39](#ref-39)]

2026年10月には、アニメ第2期に合わせて更新2.5が配信された。11月の決算発表でも、会社は本編と拡張の販売をグループの主な収益源に挙げている。2022年にアニメからゲームへ人が戻った後も、新たに作品に触れる入口は増え続けた。[[40](#ref-40)][[41](#ref-41)]

2022年12月には、開発に携わったフィリップ・ウェバーが、本編を立て直す作業を優先するため、複数人で遊ぶマルチプレイの計画を取りやめたと説明した。2023年11月には、発売時の品質について投資家を誤認させたと原告が主張した米国の集団訴訟で、185万ドルの和解が最終承認された。売上やSteamの評価には、その後に作品を手に取り、遊んだ人の反応が表れている。発売日に旧世代機で遊んだ人に起きたことや、開発の優先順位を変える過程で手放した計画も、この作品の経緯に残る。[[42](#ref-42)][[43](#ref-43)][[44](#ref-44)]

***

## 発売の判断を支える三つの仕事

### 対応機種と、約束する遊びの範囲を一緒に決める

同じ街で車を走らせる場面でも、機種が違えば、描画や読み込みに使える性能が違う。企画で対応機種を挙げるときは、その機種でどこまで同じ体験を約束するかも決めたい。たとえば混雑した通りを車で抜ける場面を選び、標準型の実機で表示の乱れや操作の重さ、中断の有無を確かめる。基準を下回ったときは、街の作りや演出を調整するのか、その機種の発売を別の日にするのかを議題にできる。発売日を共有していても、出荷できるかは機種ごとに判定できる。

### 公開する映像には、購入判断に必要な情報を添える

デモは、作品がどこへ向かうのかを伝えられる。発売前の映像には、もう一つ役割がある。プレイヤーが手元の機種で遊ぶ場面を想像し、買うかどうかを決めるための材料になることだ。どの機種で撮ったか、開発中の映像か、購入できる版で再現できるかを明示すれば、企画の魅力と製品の実像を一緒に届けられる。機種別に撮った素材を確認する機会を、発売の判断と同じ工程に入れておきたい。

### 更新のたびに、いま遊ぶと何が変わるかを伝える

2021年6月に販売が再開したとき、プレイヤーに必要だった情報は、自分のPS4でどこまで安定して遊べるかだった。2023年9月には、無料更新だけで変わる範囲と、拡張を買って増える体験が判断材料になった。更新のたびに、直ったこと、機種によって残ること、次に知らせる時期を言葉にする。しばらく離れていた人がナイトシティへ戻るかどうかを、自分で決められるだけの情報を出し続けることも、立て直しの仕事である。

***

## References

<a id="ref-1"></a>1. [Alex Donaldson「Cyberpunk 2077 Review」][1] — RPG Site、2020年12月7日。

[1]: https://www.rpgsite.net/review/10549-cyberpunk-2077-review

<a id="ref-2"></a>2. [Alex Donaldson「Cyberpunk 2077 review addendum: we have to talk about console」][2] — RPG Site、2020年12月13日。

[2]: https://www.rpgsite.net/feature/10586-cyberpunk-2077-review-addendum-we-have-to-talk-about-console

<a id="ref-3"></a>3. [Tom Ivan「Cyberpunk 2077’s performance on base PS4 called ‘unacceptable’ in Digital Foundry analysis」][3] — VGC、2020年12月10日。Digital Foundryによる計測を紹介。

[3]: https://www.videogameschronicle.com/news/cyberpunk-2077s-performance-on-base-ps4-called-not-acceptable-by-digital-foundry-analysis/

<a id="ref-4"></a>4. [Ryan Browne「The developers of Cyberpunk 2077 are offering refunds after the game suffered major bugs on console」][4] — CNBC、2020年12月14日。

[4]: https://www.cnbc.com/2020/12/14/cyberpunk-2077-cd-projekt-red-offers-refunds-after-console-game-bugs.html

<a id="ref-5"></a>5. [CD PROJEKT「Current report no. 66/2020」][5] — CD PROJEKT、2020年12月18日。

[5]: https://www.cdprojekt.com/en/investors/regulatory-announcements/current-report-no-66-2020/

<a id="ref-6"></a>6. [Reuters「Sony pulls Cyberpunk 2077 from PlayStation Store in blow to CD Projekt」][6] — Investing.com、2020年12月18日。

[6]: https://ca.investing.com/news/technology-news/sony-pulls-cyberpunk-2077-from-playstation-store-after-backlash-2320367

<a id="ref-7"></a>7. [Jason Schreier「Inside Cyberpunk 2077's Disastrous Rollout」][7] — Bloomberg、2021年1月16日。Infobae掲載版。

[7]: https://www.infobae.com/en/2021/01/16/inside-cyberpunk-207739s-disastrous-rollout/

<a id="ref-8"></a>8. [Liana Ruppert「Cyberpunk 2077's Late Development, "Fake Demo," And More Details Revealed As CDPR Responds」][8] — Game Informer、2021年1月18日。

[8]: https://gameinformer.com/2021/01/18/cyberpunk-2077s-late-development-fake-demo-and-more-details-revealed-as-cdpr-responds

<a id="ref-9"></a>9. [CD PROJEKT「Current report no. 1/2020」][9] — CD PROJEKT、2020年1月16日。

[9]: https://www.cdprojekt.com/en/investors/regulatory-announcements/current-report-no-1-2020/

<a id="ref-10"></a>10. [CD PROJEKT「Current report no. 5/2020」][10] — CD PROJEKT、2020年6月18日。

[10]: https://www.cdprojekt.com/en/investors/regulatory-announcements/current-report-no-5-2020/

<a id="ref-11"></a>11. [Daniel Hollis「‘Cyberpunk 2077’ developer responds to reports of mandatory overtime」][11] — NME、2020年9月30日。Bloombergの報道とバドフスキの説明を紹介。

[11]: https://www.nme.com/news/gaming-news/cyberpunk-2077-developer-responds-to-reports-of-mandatory-overtime-2765793

<a id="ref-12"></a>12. [Chris Kerr「CD Projekt backtracks on anti-crunch commitments ahead of Cyberpunk launch」][12] — Game Developer、2020年9月30日。Bloombergが入手した社内メールを紹介。

[12]: https://www.gamedeveloper.com/business/cd-projekt-backtracks-on-anti-crunch-commitments-ahead-of-i-cyberpunk-i-launch

<a id="ref-13"></a>13. [CD PROJEKT「Current report no. 53/2020」][13] — CD PROJEKT、2020年10月27日。

[13]: https://www.cdprojekt.com/en/investors/regulatory-announcements/current-report-no-53-2020/

<a id="ref-14"></a>14. [CD PROJEKT「Conference call following the release of Cyberpunk 2077」][14] — CD PROJEKT、2020年12月14日。投資家向け電話会議の記録。

[14]: https://www.cdprojekt.com/en/wp-content/uploads-en/2020/12/call-transcript-en.pdf

<a id="ref-15"></a>15. [Cecilia D'Anastasio「How Cyberpunk 2077 Sold a Promise—and Rigged the System」][15] — WIRED、2020年12月15日。

[15]: https://www.wired.com/story/cyberpunk-2077-bugs-reviews-nda/

<a id="ref-16"></a>16. [CD PROJEKT RED「Cyberpunk 2077 — Our Commitment to Quality」][16] — Cyberpunk 2077公式サイト、2021年1月13日。

[16]: https://www.cyberpunk.net/en/news/37298/our-commitment

<a id="ref-17"></a>17. [Jessica Conditt「CD Projekt Red co-founder apologizes for the sorry state of 'Cyberpunk 2077'」][17] — Engadget、2021年1月13日。

[17]: https://www.engadget.com/cyberpunk-2077-apology-video-roadmap-updates-2021-220043550.html

<a id="ref-18"></a>18. [CD PROJEKT「Current report no. 34/2021」][18] — CD PROJEKT、2021年6月15日。

[18]: https://www.cdprojekt.com/en/investors/regulatory-announcements/current-report-no-34-2021/

<a id="ref-19"></a>19. [Jake Laverde「‘Cyberpunk 2077’ is back for sale on the PlayStation store」][19] — NME、2021年6月21日。

[19]: https://www.nme.com/news/cyberpunk-2077-is-back-for-sale-on-the-playstation-store-2974438

<a id="ref-20"></a>20. [CD PROJEKT RED「Patch 1.5 & Next-Generation Update — list of changes」][20] — Cyberpunk 2077公式サイト、2022年2月15日。

[20]: https://www.cyberpunk.net/en/news/41435/patch-1-5-next-generation-update-list-of-changes

<a id="ref-21"></a>21. [CD PROJEKT RED「エッジランナーズアップデート（パッチ1.6）- パッチノート」][21] — Cyberpunk 2077公式サイト、2022年9月6日。

[21]: https://www.cyberpunk.net/ja/news/45388

<a id="ref-22"></a>22. [CD PROJEKT「Investor chat – CD PROJEKT Group strategy update」][22] — CD PROJEKT、2022年10月5日。アニメ配信後のプレイヤー数に関する質疑。

[22]: https://www.cdprojekt.com/en/wp-content/uploads-en/2022/10/investor-chat-cd-projekt-group-strategy-update-05102022.pdf

<a id="ref-23"></a>23. [Tom Ivan「Cyberpunk Edgerunners gets a new 'NSFW' trailer and Netflix release date」][23] — VGC、2022年8月30日。

[23]: https://www.videogameschronicle.com/news/cyberpunk-edgerunners-gets-a-new-nsfw-trailer-and-a-netflix-release-date/

<a id="ref-24"></a>24. [CD PROJEKT RED「Cyberpunk 2077 on previous-gen consoles」][24] — CD PROJEKT RED技術サポート。

[24]: https://support.cdprojektred.com/en/cyberpunk/playstation/sp-technical/issue/2239/cyberpunk-2077-on-previous-gen-consoles

<a id="ref-25"></a>25. [CD PROJEKT RED「パッチ1.61 - パッチノート」][25] — Cyberpunk 2077公式サイト、2022年11月8日。

[25]: https://www.cyberpunk.net/ja/news/46426

<a id="ref-26"></a>26. [CD PROJEKT RED「アップデート2.0」][26] — Cyberpunk 2077公式サイト、2023年9月21日。

[26]: https://www.cyberpunk.net/ja/news/49084

<a id="ref-27"></a>27. [CD PROJEKT RED「Cyberpunk 2077: Phantom Liberty arrives on September 26th!」][27] — Cyberpunk 2077公式サイト、2023年6月11日。

[27]: https://www.cyberpunk.net/en/news/48265/cyberpunk-2077-phantom-liberty-arrives-on-september-26th

<a id="ref-28"></a>28. [CD PROJEKT RED「Cyberpunk 2077: Ultimate Edition Arrives on Nintendo Switch™ 2 Today!」][28] — CD PROJEKT、2025年6月5日。

[28]: https://www.cdprojekt.com/en/media/news/cyberpunk-2077-ultimate-edition-arrives-on-nintendo-switch-2-today/

<a id="ref-29"></a>29. [CD PROJEKT「FY 2020 financial results」][29] — CD PROJEKT、2021年4月22日。

[29]: https://www.cdprojekt.com/en/investors/result-center/fy-2020-financial-results/

<a id="ref-30"></a>30. [三菱UFJリサーチ&コンサルティング「前年の年末・年間平均」][30] — 外国為替相場情報、2026年12月2日確認。三菱UFJ銀行公表の対顧客外国為替相場。ポーランド・ズウォティの年間平均の仲値（TTSとTTBの中間）は、2020年が27.45円（[2020年のページ](https://www.murc-kawasesouba.jp/fx/yearend/index.php?id=2020)）、2023年が33.54円（[2023年のページ](https://www.murc-kawasesouba.jp/fx/yearend/index.php?id=2023)）、2025年が39.89円。

[30]: https://www.murc-kawasesouba.jp/fx/year_average.php

<a id="ref-31"></a>31. [CD PROJEKT「Management Board Report on CD PROJEKT Group Activities in 2022」][31] — CD PROJEKT、2023年3月。販売実績の節を参照。

[31]: https://www.cdprojekt.com/en/wp-content/uploads-en/2023/03/management-board-report-on-cd-projekt-group-activities-in-2022-1.pdf

<a id="ref-32"></a>32. [CD PROJEKT「CD PROJEKT looks back at 2023」][32] — CD PROJEKT、2024年3月28日。

[32]: https://www.cdprojekt.com/en/media/news/cd-projekt-looks-back-at-2023/

<a id="ref-33"></a>33. [CD PROJEKT「CD PROJEKT wraps up the third quarter of 2024」][33] — CD PROJEKT、2024年11月26日。

[33]: https://www.cdprojekt.com/en/media/news/cd-projekt-wraps-up-the-third-quarter-of-2024/

<a id="ref-34"></a>34. [CD PROJEKT「CD PROJEKT wraps up the third quarter of 2025」][34] — CD PROJEKT、2025年11月26日。

[34]: https://www.cdprojekt.com/en/media/news/cd-projekt-wraps-up-the-third-quarter-of-2025/

<a id="ref-35"></a>35. [CD PROJEKT「The CD PROJEKT Groups wraps up 2025」][35] — CD PROJEKT、2026年3月19日。

[35]: https://www.cdprojekt.com/en/media/news/the-cd-projekt-groups-wraps-up-2025/

<a id="ref-36"></a>36. [Cyberpunk 2077公式Blueskyの投稿][36] — Bluesky、2026年7月3日。

[36]: https://bsky.app/profile/cyberpunk.net/post/3mpqfx6cqhs2p

<a id="ref-37"></a>37. [CD PROJEKT RED「Management Board report on the activities of the CD PROJEKT RED Group and CD PROJEKT RED S.A. between 1 January and 30 June 2026」][37] — CD PROJEKT RED、2026年9月2日。決算期後の出来事を参照。

[37]: https://www.cdprojekt.com/en/wp-content/uploads-en/2026/09/management-board-report-on-cd-projekt-red-group-activities-in-h1-2026.pdf

<a id="ref-38"></a>38. [CD PROJEKT「CD PROJEKT Group presentation - Q1 2024」][38] — CD PROJEKT、2024年5月28日。Steamで月ごとに投稿されたレビューの好評率。

[38]: https://www.cdprojekt.com/en/wp-content/uploads-en/2024/05/cd-projekt-group-presentation-q1-2024-3.pdf#page=3

<a id="ref-39"></a>39. [Valve「Cyberpunk 2077」][39] — Steam、2026年12月2日確認。言語別の購入者レビュー欄を参照。

[39]: https://store.steampowered.com/app/1091500/Cyberpunk_2077/

<a id="ref-40"></a>40. [CD PROJEKT RED「Cyberpunk 2077's Edgerunners 2 Update (2.5) is out now!」][40] — Cyberpunk 2077公式サイト、2026年10月22日。

[40]: https://www.cyberpunk.net/en/news/52125/cyberpunk-2077s-edgerunners-2-update-2-5-is-out-now

<a id="ref-41"></a>41. [CD PROJEKT RED「CD PROJEKT RED wraps up the third quarter of 2026」][41] — CD PROJEKT RED、2026年11月24日。

[41]: https://www.cdprojekt.com/en/media/news/cd-projekt-red-wraps-up-the-third-quarter-of-2026/

<a id="ref-42"></a>42. [Justin Carter「CDPR designer explains why Cyberpunk 2077's multiplayer got cut」][42] — Game Developer、2022年12月5日。

[42]: https://www.gamedeveloper.com/business/cdpr-designer-explains-why-i-cyberpunk-2077-i-s-multiplayer-got-cut

<a id="ref-43"></a>43. [Tom Ivan「CD Projekt to settle Cyberpunk 2077 investor lawsuit for $1.85 million」][43] — VGC、2023年1月6日。

[43]: https://www.videogameschronicle.com/news/cd-projekt-to-settle-cyberpunk-2077-investor-lawsuit-for-1-85-million/

<a id="ref-44"></a>44. [CD PROJEKT「Current report no. 42/2023」][44] — CD PROJEKT、2023年11月28日。

[44]: https://www.cdprojekt.com/en/investors/regulatory-announcements/current-report-no-42-2023/

----

このブログは、Perplexity、Claude、ChatGPT、Meta Muse の4つのAIの支援を受けて制作しています。この文書は、引用画像を除き、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) で提供しています。
