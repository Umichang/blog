---
description: "iPad版をそのまま配信する方法、Mac向けの版を用意する方法、Windows版の処理を変換する方法を比べ、操作や購入、セーブデータの引き継ぎをどう設計し、macOSの更新にどう備えるかを考える。"
category: hardware-tech-protection
difficulty: yellow
---

# Macにゲームを届ける三つの道――iPad版、Mac向けの版、Windows版の翻訳

2026年12月14日19時30分、『アークナイツ：エンドフィールド』の公式Xが、短い告知を出した。[[1](#ref-1)]

<blockquote class="twitter-tweet" data-dnt="true"><p lang="ja" dir="ltr">『アークナイツ：エンドフィールド』Mac App Store版リリース決定！ 乞うご期待！</p>&mdash; アークナイツ：エンドフィールド (@AKEndfieldJP) <a href="https://x.com/AKEndfieldJP/status/2132422854193123505">2026年12月14日</a></blockquote>

<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

すでにiPadで遊んでいる人なら、同じアプリをMacにもダウンロードできるようになるのか、と気になるかもしれない。告知時点で、iOS版のApp Storeの互換性欄にはiPhone、iPad、Apple Visionの記載があり、Macは含まれていない。[[2](#ref-2)]

今回分かったのは、Mac App Storeでのリリースが決まったことだ。どの方式で届けるか、配信日や対応機種はまだ公表されていない。

実は「Macで遊べる」という同じ一言の裏に、作り手にとってはずいぶん違う仕事がある。違いがはっきりするのは、発売の日と、何年か後にMacの基本ソフトであるmacOSが大きく変わる日だ。

***

## 1. Apple Siliconで何が変わったか

ゲームのプログラムを実行するCPUには、読み取れる命令の種類が決まっている。Intel製のCPUを搭載したMacが使ってきたのは、x86と呼ばれる系統の命令だ。

Appleは2020年から、MacのCPUをIntel製から自社設計のApple Siliconへ切り替え始めた。Apple Siliconが使うarm64は、iPhoneやiPadと同じ系統の64ビットの命令だ。AppleはMacの切り替えを発表した際、すべての製品で共通の設計を使うことになると説明した。[[3](#ref-3)]

これで、iPad向けに作ったゲームをMacでも動かす道が開けた。[[4](#ref-4)]同時に、以前のMac向けに作ったゲームには、Intel向けの命令を新しいMacが読める形に訳す仕事が生まれた。

***

## 2. 同じ「Macで遊べる」に至る三つの道

まず、プレイヤーがストアで目にする二つの言葉を分けておこう。『崩壊3rd』のApp Storeには「iPad用に設計」と表示される。一方の「ユニバーサル購入」は、一度の購入でiPhone、iPad、Macのそれぞれで遊べる売り方だ。[[5](#ref-5)][[6](#ref-6)]

| 元の版 | 主な作業 | 例 | プレイヤーから見た違い |
|---|---|---|---|
| 道1　iPhone・iPad版 | 同じアプリをMacにも配信し、画面と操作を確かめる | 『崩壊3rd』[[5](#ref-5)] | Macで「iPad用に設計」と表示されたアプリを入手して遊ぶ |
| 道2　Mac向けに用意した版 | Mac向けにゲームを仕上げ、iPhone・iPad版とユニバーサル購入でまとめる | 『DEATH STRANDING DIRECTOR'S CUT』[[6](#ref-6)][[7](#ref-7)] | 一度の購入で、それぞれの対応機器に合った版を入手できる |
| 道3　Windows版 | Windows向けのプログラムとmacOSの間に、処理の違いを取り持つソフトを入れる | 『ファイナルファンタジーXIV』（以下、FF14）のMac版[[8](#ref-8)] | Mac版として起動できる。OSを更新するときは、間に入るソフトも含めた動作確認が要る |

道1と道2の違いは、Macで受け取るのがiPadと同じアプリか、Mac向けに用意した版かにある。別々に作った版を一つの商品として売ることもできる。

たとえば『DEATH STRANDING DIRECTOR'S CUT』は、Appleが開発者向けに開く会議「WWDC 2023」でMacへの登場が発表され、2024年1月30日にiPhone、iPad、Mac向けに同時発売された。[[6](#ref-6)][[7](#ref-7)] Mac版を担当するチームには、Macでの操作や表示を仕上げ、更新のたびにその版を検証する仕事がある。プレイヤーが一度買えば済むことと、作り手が何種類の版を保守するかは、別々に決めることなのだ。

道1では、タッチ操作を前提に作った画面が机の上でどう使えるかが問題になる。道3では、ゲームが頼る翻訳の仕組みを誰がいつまで提供するかが、運営の予定に関わってくる。

***

## 3. 道1は「移植なし」でも作業がある

Appleの開発者向けヘルプによると、Apple Silicon搭載のMacには、iOSと同じようにアプリを動かす実行環境と、画面表示や入力などの共通機能をまとめたフレームワークがある。互換性のあるiPhone・iPad向けアプリは、Mac向けにプログラムを作り替える移植の工程を経ずに、Mac App Storeで配信できる。配信するかどうかは開発者がアプリごとに選べる。[[4](#ref-4)]

『崩壊3rd』のApp Storeを見ると、「iPad用に設計」とあり、Macの動作条件にはmacOS 11.0以降と、Apple M1以降のチップが並ぶ。[[5](#ref-5)] HoYoverseが2024年4月25日に発表したMac対応には、キーボードとマウス、コントローラーでの操作も含まれていた。画面を1秒間に何回更新できるかを示すリフレッシュレートは、最大120Hzに対応する。[[9](#ref-9)][[10](#ref-10)]

ここで、画面の左下に移動用のスティック、右下に攻撃と回避のボタンがあるゲームを想像してほしい。iPadを両手で持てば、左右の親指が同時に届く。マウスで動かす画面上の矢印、つまりポインターは一つだ。左下を押し続けながら、同時に右下を押すにはどうするか。

移動をキーボードに割り当てれば、右手で攻撃を選べる。次は、画面のどこに移動用のキーを案内するか。途中でコントローラーを手に取ったら、画面の案内もボタン名に切り替わるか。ウィンドウを横に広げたり狭めたりしたときに、操作ボタンと案内が重ならないか。元のアプリが動いたところから、プランナーの確認が始まる。

Macへの配信を見送る選択肢もある。冒頭の『アークナイツ：エンドフィールド』も、これまでiOS版の配信対象にMacを含めていなかった。[[2](#ref-2)] ストアの欄から分かるのは、そこまでだ。

***

## 4. 道3の期限を誰が決めるのか

### FF14が最初に越えたのは、WindowsとMacの違い

2015年6月23日、FF14のMac版は、拡張パッケージ『蒼天のイシュガルド』と同時に発売された。[[11](#ref-11)] まだMacもIntel製のCPUを使っていた時代だ。CPUの命令が同じ系統でも、ゲームがOSに絵を描かせたり、いくつもの仕事を同時に進めたりする方法は異なる。

当時のMac版は、Windows用の実行ファイルを、中間にソフトを挟んで動かす構成だった。動作の重さについて、スクウェア・エニックスは三つの理由を説明した。[[8](#ref-8)]

- **絵を描く仕組み** ゲームが描画を頼む窓口が、Windows版のDirectXからMac版ではOpenGLに変わり、同じ性能を引き出すのが難しかった。
- **仕事を並行して進める仕組み** 複数の処理にCPUの時間をどう割り振るかが違うため、並行して処理しても速度が上がりにくく、画面を1枚描く時間にもばらつきが出た。
- **間を取り持つソフトの負荷** Windows向けの処理をMacで実行できるように変換する作業にも、時間がかかった。

スクウェア・エニックスは販売を一時停止し、返金にも応じた。[[12](#ref-12)] その後、2019年6月にはCodeWeavers社と共同開発した64ビット版を送り出した。[[13](#ref-13)]

### 次に変わったのは、Mac自身が読める命令

それから7年余りたった2026年12月7日、FF14の公式サイトに「macOS Golden Gate サポート開始のお知らせ(12/7)」が載った。macOS Golden Gate（27.2）での動作確認が済み、サポートを開始したという知らせだった。同じ告知の後半には、次のmacOSに向けて、ゲームの動かし方そのものを変える計画が記されている。[[14](#ref-14)]

現行のMac版が使っているRosettaは、Intel向けのアプリの命令を、Apple Silicon搭載のMacで実行できる形に訳すAppleの翻訳環境だ。[[15](#ref-15)] 2015年に問題になったのはWindowsとmacOSの違いで、今度はIntelとApple Siliconの違いである。ひと口に「翻訳」と呼んでも、何と何の間を取り持つかが違う。

Appleの開発者向け文書では、Intel向けアプリ全般に使えるRosettaの提供はmacOS 27までだ。macOS 28以降は、すでに保守が止まり、Intel向けの仕組みに頼っている古いゲームを支えるために、一部の機能を残すとしている。どの機能が残り、どのゲームが動き続けるかまでは示されていない。[[15](#ref-15)]

これを受けてスクウェア・エニックスは、FF14のMac版をRosettaを使わずに動作する形へ更新する計画を明らかにした。更新時期は未定だ。[[14](#ref-14)] macOS 27.2で遊べることと、次のOSでも同じ仕組みで遊べることは、別の約束になる。

Appleはもう一つ、Intel搭載のMac本体についても予定を示している。2025年のWWDCで、macOS 26 TahoeがIntel搭載Mac向けの最後の大規模なOS更新になると発表した。Tahoeに対応するIntel搭載Macには、その後も3年間、セキュリティ更新が続くとされた。[[16](#ref-16)][[17](#ref-17)]

### プレイヤーが作った道にも、同じ期限がある

Windows向けのソフトをほかのOSで動かすためのオープンソースのソフトに、Wineがある。CodeWeavers社がWineをもとに製品化したのがCrossOverだ。プレイヤーの側でも、こうした仕組みを使ってWindows版のゲームをMacで遊ぶ取り組みが続いてきた。

FF14には「XIV on Mac」という非公式のランチャーがある。ランチャーとは、ゲームを起動するためのアプリだ。XIV on MacはWineを使い、ゲームを動かす環境の準備から起動までを受け持つ。ソースコードが公開されており、現在の対象はApple Silicon搭載のMacに限られる。[[18](#ref-18)]

編者は、かつてXIV on Macの画面や案内を日本語にする作業に貢献していた。公式のランチャーから起動すると、一部のゾーンで画像が大きく乱れるなど、長年直らない不具合があった。XIV on Macは、WineやCrossOverのオープンソース部分を組み合わせ、安定して遊べるようにするためのランチャーだ。

Apple Silicon専用のランチャーでも、そこからゲームを動かす過程でRosetta 2に頼っている。このため編者は、次のmacOSで、このランチャーは今の役割を終えると見ている。これは編者の見通しで、Appleが個別のゲームについて示した動作判定ではない。

公式版を保守するチームにも、遊び続けるために工夫を重ねてきたプレイヤーにも、同じOSの更新が迫ってくる。翻訳の仕組みを借りていると、そのままの構成で次のOSに対応できる期限を、OSの提供元が決めることになる。

***

## 5. プランナーがMac対応を決める前に確かめること

Mac対応の予定表を作るなら、最初の配信日と一緒に、次のmacOSで何を確かめ直すかも書いておきたい。三つの道を選ぶときには、次の六つが判断材料になる。

- **入力** 移動、攻撃、回避などの操作ごとに、タッチ、キーボードとマウス、コントローラーの対応表を作る。機器を持ち替えたときに、画面の操作案内も切り替わるか。
- **画面** 画面の縦横比やウィンドウの大きさを変えても、必要な情報が読めるか。高いリフレッシュレートでの表示はどこまで確かめるか。
- **購入と引き継ぎ** ユニバーサル購入にするか。iPhoneやiPadで保存した続きからMacで遊べるか。一度の購入で入手できる範囲と、セーブデータを引き継げる範囲を分けて案内できるか。
- **動作環境の表記** 対応するチップとmacOSの版を、購入前に自分のMacと照合できる形で示せるか。
- **OSの予定表** どの部分が翻訳や互換性を支えるソフトに頼っているか。その提供はいつまで続き、代わりの方法をいつから試す必要があるか。
- **配信を見送る判断** Macの操作や画面では遊びの核を保てないとき、配信を見送るか。何を確認できたら改めて配信を決められるか。

***

## おわりに

「Mac App Store版リリース決定」という一行を見たプレイヤーが知りたいのは、自分のMacでいつから遊べるかだ。長く遊んでいる人には、もう一つ切実な問いがある。次にMacを買い替えたり、OSを更新したりしたときも、同じゲームの続きが遊べるだろうか。

Macにゲームを届けることは、対応する版を一つ増やすと同時に、その道を選んだ後、何に期限を握られるかを選ぶことでもある。

***

## References

<a id="ref-1"></a>1. [アークナイツ：エンドフィールド公式Xの投稿][1] — X、2026年12月14日19時30分。

[1]: https://x.com/AKEndfieldJP/status/2132422854193123505

<a id="ref-2"></a>2. [GRYPHLINE「アークナイツ：エンドフィールド」][2] — App Store、2026年12月14日閲覧。

[2]: https://apps.apple.com/jp/app/id6752642477

<a id="ref-3"></a>3. [Apple「Apple announces Mac transition to Apple silicon」][3] — Apple Newsroom、2020年6月22日。

[3]: https://www.apple.com/newsroom/2020/06/apple-announces-mac-transition-to-apple-silicon/

<a id="ref-4"></a>4. [Apple「Appleシリコン搭載MacにおけるiPhoneおよびiPad向けアプリの配信状況の管理」][4] — App Store Connectヘルプ、2026年12月14日閲覧。

[4]: https://developer.apple.com/jp/help/app-store-connect/manage-your-apps-availability/manage-availability-of-iphone-and-ipad-apps-on-macs-with-apple-silicon/

<a id="ref-5"></a>5. [HoYoverse「崩壊3rd」][5] — App Store、2026年12月14日閲覧。

[5]: https://apps.apple.com/jp/app/id1172809651

<a id="ref-6"></a>6. [ファミ通.com「『デス・ストランディング ディレクターズカット』iPhone、iPad、Mac版が1月30日に発売決定。40%オフの特別価格で購入できる予約注文も開始」][6] — ファミ通.com、2024年1月24日。

[6]: https://www.famitsu.com/news/202401/24332110.html

<a id="ref-7"></a>7. [Tim Hardwick「Death Stranding Director's Cut Now Available on iPhone, iPad, and Mac」][7] — MacRumors、2024年1月30日。

[7]: https://www.macrumors.com/2024/01/30/death-stranding-directors-cut-iphone-mac/

<a id="ref-8"></a>8. [中村聖司「『FFXIV』、Mac版のパフォーマンスについて公式コメントを発表」][8] — GAME Watch、2015年7月1日。

[8]: https://game.watch.impress.co.jp/docs/news/709635.html

<a id="ref-9"></a>9. [Honkai Impact 3rd「Honkai Impact 3rd will be globally available in Mac App Store!」][9] — HoYoLAB、2026年12月14日閲覧。

[9]: https://www.hoyolab.com/article/27394769

<a id="ref-10"></a>10. [HoYoverse「Honkai Impact 3rd Launching v7.4 [Invitation to the Mad Banquet] on APR 25」][10] — Games Press、2024年4月25日。

[10]: https://gamespress.com/Honkai-Impact-3rd-Launching-v74-Invitation-to-the-Mad-Banquet-on-APR-2

<a id="ref-11"></a>11. [吉田ヒロ「FFがMacで遊べる！ファイナルファンタジーXIVのMac版が6月23日に登場」][11] — 週刊アスキー、2015年3月8日。

[11]: https://weekly.ascii.jp/elem/000/002/631/2631161/

<a id="ref-12"></a>12. [Tom Sykes「Final Fantasy XIV Mac port pulled from sale, refunds offered」][12] — PC Gamer、2015年7月6日。

[12]: https://www.pcgamer.com/final-fantasy-xiv-mac-port-pulled-from-sale-refunds-offered

<a id="ref-13"></a>13. [CodeWeavers「CodeWeavers Partners with FINAL FANTASY XIV Dev Team」][13] — CodeWeavers、2019年6月28日。

[13]: https://www.codeweavers.com/about/news/press/20190628

<a id="ref-14"></a>14. [スクウェア・エニックス「macOS Golden Gate サポート開始のお知らせ(12/7)」][14] — The Lodestone、2026年12月7日。

[14]: https://jp.finalfantasyxiv.com/lodestone/news/detail/af644b23311082573ae0e7e2e932b4b56d867074

<a id="ref-15"></a>15. [Apple「About the Rosetta translation environment」][15] — Apple Developer Documentation、2026年12月14日閲覧。

[15]: https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment

<a id="ref-16"></a>16. [Sam Chapman「macOS Tahoe is the end of the line for Intel Macs」][16] — Engadget、2025年6月9日。

[16]: https://www.engadget.com/computing/macos-tahoe-is-the-end-of-the-line-for-intel-macs-113036626.html

<a id="ref-17"></a>17. [Thomas Claburn「Apple says macOS 26 will be the last to support Intel chips」][17] — The Register、2025年6月10日。

[17]: https://www.theregister.com/2025/06/10/apple_macos_26_last_intel_support/

<a id="ref-18"></a>18. [marzent「XIV on Mac」][18] — GitHub、2026年12月14日閲覧。

[18]: https://github.com/marzent/XIV-on-Mac

----

このブログは、Perplexity、Claude、ChatGPT、Meta Muse の4つのAIの支援を受けて制作しています。この文書は、引用画像を除き、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) で提供しています。
