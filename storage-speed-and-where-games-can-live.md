---
description: "PS5、Xbox Series X｜S、Nintendo Switch 2、PCの読み込みを比べ、ストレージの高速化がゲームの作り方と、遊べる置き場所の条件をどう変えたかを解説する。"
category: hardware-tech-protection
difficulty: green
---

# ロードが速くなると、ゲームの置き場所が変わる――SSDとキーカードから考える読み込み設計

> **注意**：本稿の数値と状況は2026年12月13日時点のものです。Nintendo Switch 2の内蔵ストレージとゲームカードの読み込み速度は、任天堂の公表値ではなく推定値です。

Nintendo Switch 2のキーカード版を買い、カードを本体に挿す。遊び始めようとソフトを選ぶと、最初に始まるのはゲーム本編のダウンロードだ。箱を開けてカードを挿したのに、なぜそのまま遊べないのか。[[1](#ref-1)]

仕組みの答えは、カードに入っているのが起動用の鍵だけだからだ。設計の答えを考えるには、ゲーム本編をどこから読み、いつまでに画面へ出すかを見る必要がある。ストレージは、ゲームのデータを保存しておく場所である。その読み込みが速くなると、次の場所を表示するまでの待ち時間が縮み、作り手が選べる演出が増える。その演出が一定の速さを前提にするなら、遊ぶときの置き場所にも条件が付く。

***

## 1. 読み込み画面はなぜあったのか

PS4版『Marvel’s Spider-Man』の街を移動すると、区画が変わっても郵便ポストやゴミ袋が目に入る。作る側から見ると、同じ小物を次の区画でも表示するには、そのデータを必要な時刻までに用意する仕事がある。起動時や場面の切り替えで見える読み込み画面は、必要なデータがそろうまでの時間を確保する手段の一つだった。

HDD（ハードディスク）は、回転する円盤にデータを保存する装置だ。読み取り部を目的の場所まで動かすことをシークと呼び、離れた場所にあるデータを何度も読むと、その待ち時間が積み重なる。そこでPS4版では街を区画ごとのデータの塊にまとめ、共通の小物も区画ごとに複製した。それぞれの塊をまとめて読めば、離れた場所を探しに行く回数を減らせる。2020年にPS5の設計を解説したマーク・サーニー氏は、1.6MBのゴミ袋のデータが約600区画に入り、街のデータが一晩で約1GB増えた例を紹介した。[[2](#ref-2)]

SSDは、半導体メモリーにデータを保存する装置で、HDDのように読み取り部を動かす時間がかからない。共通の小物を離れた場所から読み出しやすくなるため、シークを減らす目的で置いた複製を省ける。Insomniac Gamesのマイク・フィッツジェラルド氏によると、PS5版の『Marvel’s Spider-Man』2作品は、より高品質な素材を使いながら、PS4版よりインストール容量が約25%小さくなった。[[3](#ref-3)]

この時代に扉やエレベーターで待ち時間をどう隠したかは、[ゲームにおける「ロード時間の隠蔽」技術史](history-of-hiding-load-times-in-games.md)で扱っている。

***

## 2. PS5とXboxは、読み込みと展開を一緒に速くした

街のデータを読めても、すぐに画面に出せるとは限らない。圧縮はデータを保存しやすい小さな形に変えることで、展開はそれをゲームが使える形に戻すことだ。保存時に圧縮したデータは、SSDから読んだ後で展開する。読み込みが速くても、展開が追いつかなければ、使えるデータが届くまでの待ちは残る。

GB/sは、1秒間に扱えるデータの量をギガバイトで示す単位である。同じGB/sでも、ここではSSDが読み出す時点の量と、圧縮を解いてゲームへ渡す量を分ける。前者の「生の読み出し速度」は、保存された圧縮済みファイルを展開する前に数えた値であり、元のファイルの圧縮前サイズを数えた値とは区別する。

PS5の発表時の内蔵SSDは825GBで、生の読み出し速度は5.5GB/s。圧縮を解いた後の実効値は、通常8〜9GB/s程度とされる。サーニー氏は、展開専用の回路が担う処理を、CPUのコア9個分に相当すると説明した。CPUのコアは命令を実行する処理単位であり、この説明は展開という特定の仕事を比較したものである。[[2](#ref-2)][[4](#ref-4)][[5](#ref-5)]

Xbox Series X｜Sでは、生の読み出し速度が2.4GB/s、専用回路で展開した後の実効値が4.8GB/sである。Xbox Velocity Architectureは、独自のNVMe SSD、専用の展開回路、DirectStorage、Sampler Feedback Streaming（SFS）の四つを組み合わせる。NVMeは、高速なSSDと本体がデータの読み書きをやり取りするための規格である。DirectStorageは、ゲームがストレージへ読み込みを効率よく依頼するための仕組みだ。SFSは、テクスチャ、つまり物の表面を描くための画像のうち、画面に必要な部分を選んで読む。マイクロソフトは、SFSによってメモリー容量とSSDの読み込み帯域を実効的に平均約2.5倍にできると説明している。[[6](#ref-6)][[7](#ref-7)]

2021年の『ラチェット＆クランク パラレル・トラブル』には、次元をまたいで場所が入れ替わる場面がある。フィッツジェラルド氏によると、一連の場面では、次元の間にある空間へ入ってから、古い場所のデータを捨て、新しい場所を読み込む。この入れ替え全体が約0.7秒の間に起きる。[[8](#ref-8)] 開発側は、移動先の先読みを省き、切り替えの短い時間に読み込みを収められた。

***

## 3. 速さを前提にすると、起動できる置き場所が絞られる

PS5の本体がいっぱいになったら、PS5用ゲームをUSB外付けストレージに移して保管できる。遊ぶときは本体ストレージか増設した対応M.2 SSDへ戻す。PS4用ゲームは、同じPS5でもUSB外付けから直接プレイできる。ゲームを保存できる場所と、そのゲームを起動できる場所は別の条件で決まる。[[9](#ref-9)][[10](#ref-10)]

M.2は、PS5に増設できる細長い基板型SSDの形状規格である。ソニーは対応するM.2 SSDの連続読み出しを5,500MB/s以上と推奨している。これは展開前の読み出し速度の目安で、必須条件とは区別される。推奨値を超える製品でも、すべてのゲームが内蔵SSDと同じ性能で遊べるとは限らないと案内している。[[10](#ref-10)]

Xbox Series X｜Sでも、専用の読み込み性能を必要とする最適化タイトルの起動先は、内蔵SSDか専用のストレージ拡張カードである。USB外付けはこうしたゲームの保管先として使える。専用カードについては、マイクロソフトが内蔵SSDと同等の性能を案内している。[[7](#ref-7)][[11](#ref-11)] プランナーから見れば、対応する増設先まで含めて、どの場所からなら演出に必要な時間を守れるかを決めた例である。

***

## 4. Switch 2では、本体、microSD Express、ゲームカードで読み込みが変わる

Switch 2の本体保存メモリーは256GBと、初代Nintendo Switchの8倍である。UFSは、携帯機器などで使われる内蔵フラッシュストレージの規格だ。任天堂は読み出し・書き込み速度が大幅に向上したと案内している。[[12](#ref-12)][[13](#ref-13)] ゲームの保存先を増やすには最大2TBのmicroSD Expressカードを使う。従来のmicroSDカードの用途は、初代Switchで撮った画面写真や動画をコピーする場合に限られる。ゲームを新しい本体へ持っていっても、古いカードをそのままインストール先にすることはできない。microSD Expressの規格上の転送速度の上限は985MB/sである。[[13](#ref-13)][[14](#ref-14)]

内蔵ストレージはUFS 3.1で最大約2.1GB/s、ゲーム本編を収録する通常のゲームカードは特許の記述に基づいて約400MB/sと推定されている。いずれも展開前の読み出し側の目安である。同じ種類の指標でPS5の5.5GB/sと比べると、PS5はSwitch 2の内蔵の約2.6倍、通常のゲームカードに対しては10倍台となる。Switch 2にも、LZ4という圧縮形式を専用回路で解くファイル展開エンジンがある。[[15](#ref-15)][[16](#ref-16)][[17](#ref-17)]

### 置き場所を変えて同じゲームを測る

Digital Foundryは、ゲームを本体、microSD Express、通常のゲームカードから読み込む時間を測った。ここで測っているのはプレイヤーが待った時間であり、ストレージ単体の転送速度とは測る対象が異なる。[[18](#ref-18)][[19](#ref-19)]

| 作品・計測場面 | 本体保存メモリー | microSD Express | 通常のゲームカード |
|---|---:|---:|---:|
| 『マリオカート ワールド』の起動 | 16.42秒 | 15.92秒 | 24.90秒 |
| 『マリオカート ワールド』のレース読み込み | 6.57秒 | 8.03秒 | 11.83秒 |
| 『Cyberpunk 2077』の読み込み | 23.30秒 | 23.25秒 | 29.30秒 |

この計測では、本体とmicroSD Expressは起動や『Cyberpunk 2077』の計測でほぼ並び、レースの読み込みでは本体がやや速かった。通常のゲームカードは3場面とも最も時間がかかった。移植の要件としてストレージをどう見るかは、[Nintendo Switch 2へ移植できるゲームは何で決まるのかの第4節](switch-2-portability-four-axes.md#4-ストレージは世界をつなぐコストを変えた)で扱っている。

### キーカードを選ぶ理由は作品によって変わる

キーカードに入っているのは起動用のキーである。初回はインターネット経由でゲーム本編をダウンロードし、本体かmicroSD Expressに保存する。遊ぶ間はカードを挿したままにする。別のSwitch 2本体で初めて遊ぶなら、その本体でもダウンロードする。必要な空き容量はパッケージの底面で確認できる。[[1](#ref-1)]

この形式が選ばれる理由については、開発者の説明、製造費の報道、任天堂の回答がある。

- **読み込み速度**。Ubisoftのゲームエンジン「Snowdrop」で音声システムを設計するRob Bantin氏は、2025年9月4日にBlueskyで、『スター・ウォーズ 無法者たち』ではSwitch 2のゲームカードで目標品質に必要な性能が得られず、カードの費用が議論に出た記憶はないと述べた。翌日、VGCがこの発言を報じた。任天堂のストアでは同作の容量は19.4GBであり、64GBのゲームカードに収まる大きさである。[[20](#ref-20)][[21](#ref-21)][[22](#ref-22)]『ファイナルファンタジーVII リメイク』シリーズの浜口直樹氏も、ドイツのJPGAMES.DEのインタビューで、自分たちのように高精細なゲームを作る開発者にとって、最大の問題は読み込み速度だと説明した。VGCは同年9月25日にこの発言を報じた。[[23](#ref-23)][[24](#ref-24)]
- **カードの製造費**。2026年12月3日のKotakuによれば、Game FileのStephen Totilo氏が業界筋から聞いた話では、64GBのゲームカードでソフトを出す際のカードの費用は1本あたり17〜20ドルである。[[25](#ref-25)]
- **任天堂の回答**。任天堂は、2027年3月4日発売予定の『星のカービィ ワールドビヨンド』のパッケージ版をキーカードと発表した。Kotakuには、ソフトの内容に応じて最も適した形態を判断していると回答した。[[25](#ref-25)][[26](#ref-26)]

速度は形式を選ぶ理由の一つであり、少なくとも一部の開発者は、それを主な理由に挙げている。キーカードを選ぶと、プレイヤーが店で受け取るものはカードのまま、ゲームが動く場所は本体かmicroSD Expressになる。

***

## 5. PCの「SSD必須」は、動作環境の線引きである

WindowsのDirectStorageは、Xboxの読み込み用APIをPCに持ち込んだものだ。APIとは、ゲームからOSなどの機能を呼び出すための取り決めである。PCでは、同じゲームを入れるストレージや、画像処理を担当するGPUがプレイヤーごとに違う。DirectStorageの更新は、その環境差を扱う方法も増やしてきた。

| 版 | 追加されたこと |
|---|---|
| 1.0（2022年3月） | Windows向けの初版。多数の読み込み要求を効率よく処理する。 |
| 1.1（2022年） | GPUでの展開と、それに向いた圧縮形式GDeflateを追加した。 |
| 1.2（2023年4月） | OSが読み込んだデータを一時的に保持して渡す「バッファードI/O」を選べるようになった。HDDでも同じAPIを使い、SSDと共通のコードでストレージに合わせた読み方を選べる。 |
| 1.4（2026年12月1日） | 圧縮形式Zstdに対応し、GPUとCPUのどちらでも展開できるようになった。素材を圧縮しやすい形に整えるGame Asset Conditioning Library 1.2も同時に公開された。 |

DirectStorage自体はHDDで使える。どのストレージでどの水準の遊びを提供するかは、ゲーム側が決める。[[27](#ref-27)][[28](#ref-28)][[29](#ref-29)][[30](#ref-30)]

『ラチェット＆クランク パラレル・トラブル』のPC版はDirectStorageとGPUによる展開を使い、最低動作環境にHDDを含め、SSDを推奨した。Digital Foundryの分析では、上位のPC環境ならHDDでもゲームプレイの約8割はSSDと同じ速さで進んだが、残る約2割やカットシーンでは、引っかかりや音ずれが出た。また発売当初は、一部のGPUでDirectStorageを使う際に性能が落ちる問題も報告された。後のNVIDIAドライバーでは、DirectStorageとNVIDIA Reflexの組み合わせによる性能の変動が修正項目に挙がった。[[31](#ref-31)][[32](#ref-32)][[33](#ref-33)][[34](#ref-34)]

『Cyberpunk 2077』は2023年9月21日のアップデート2.0でPCの最低動作環境を変更し、SSDを必須とした。開発元は、HDDなどでは一度に読み出せる量が足りず、新しいコンテンツのデータをプレイ中に適切なタイミングで読み込めない可能性を挙げている。『Starfield』もPCの最低動作環境にSSDを指定している。[[35](#ref-35)][[36](#ref-36)][[37](#ref-37)]

商品ページにある「SSD必須」は、開発元が動作確認やサポートの対象とする環境を示す。対象外では動作や快適さの保証を受けられず、起動可否そのものは個別の実装による。家庭用ゲーム機では、対応外の保存先に置いたゲームを本体が起動させない場合がある。仕様を書くときは、動作環境の表示と実際の起動制御をそれぞれ決める。

***

## 6. プランナーが仕様に書くこと

「ファストトラベルで目的地へ移る」と仕様書に書くときは、どこにインストールしたゲームで、いつから操作を再開できるかまで決める。読み込みが終わるまでの扱いを、演出、動作環境、QA（品質確認）がそれぞれ同じ条件で読めるようにする。

- **最低条件にする置き場所を決める。** 本体、対応する拡張ストレージ、USB外付け、ゲームカードのうち、保存できる場所と起動できる場所を明記する。
- **遅い置き場所での挙動を決める。** 起動を止めて移動先を案内するか、警告を出して起動するか、読み込む素材の品質を落として動かすかを決める。
- **読み込みに頼る演出を洗い出す。** 場所の切り替え、ファストトラベル、死亡からの復帰について、遅い置き場所でも同じ演出を成立させるか、待ち方を変えるかを決める。
- **買う前に分かる場所へ条件を書く。** キーカードならパッケージに必要な空き容量を、PCなら商品ページの動作環境にSSDの必須・推奨を示す。ダウンロードに必要な時間の見積もりは、[何GBを、いつ、何分で運ぶか](planner-network-intro-extra-data-size-and-transfer-time.md)で扱っている。
- **QAは置き場所ごとに試す。** 起動に加え、ファストトラベルや復帰で操作を受け付けるまでの時間、移動中の引っかかり、映像と音のずれを確かめる。起動対象外の場所では、移動先の案内が出るかも確認する。

***

## おわりに

ゲームカードを挿したあとに始まるダウンロードは、これからゲーム本編をどこから読むかを決める手続きでもある。読み込みが速くなると、プレイヤーの待つ時間が縮み、作り手は次の場所を切り替えの最中に用意できる。その短い時間を前提に演出を組めば、今度は演出の側が、ゲームを置ける場所を決める。遊びの仕様と一緒に置き場所を決めるのは、その時間をプレイヤーの手元でも守るためである。

***

## References

<a id="ref-1"></a>1. [任天堂「キーカードについて」][1] — 任天堂、2026年12月13日閲覧。

[1]: https://www.nintendo.com/jp/games/switch2/key-card/index.html

<a id="ref-2"></a>2. [Digital Foundry「PlayStation 5 uncovered: the Mark Cerny tech deep dive」][2] — Digital Foundry、2020年。マーク・サーニー氏によるデータ複製と展開回路の解説。

[2]: https://www.digitalfoundry.net/articles/digitalfoundry-2020-playstation-5-the-mark-cerny-tech-deep-dive

<a id="ref-3"></a>3. [Sammy Barker「Marvel's Spider-Man File Sizes Are 25 Per Cent Smaller on PS5」][3] — Push Square、2020年11月19日。フィッツジェラルド氏の発言を掲載。

[3]: https://www.pushsquare.com/news/2020/11/marvels_spider-man_file_sizes_are_25_per_cent_smaller_on_ps5

<a id="ref-4"></a>4. [Hideaki Nishino「Unveiling New Details of PlayStation 5: Hardware Technical Specs」][4] — PlayStation.Blog、2020年3月18日。発売時の仕様。

[4]: https://blog.playstation.com/archive/2020/03/18/unveiling-new-details-of-playstation-5-hardware-technical-specs/

<a id="ref-5"></a>5. [Digital Foundry「PlayStation 5: the specs and tech that deliver Sony's next-gen vision」][5] — Digital Foundry、2020年。SSDの読み出しと展開後の実効値。

[5]: https://www.digitalfoundry.net/articles/digitalfoundry-2020-playstation-5-specs-and-tech-that-deliver-sonys-next-gen-vision

<a id="ref-6"></a>6. [Jason Ronald「A Closer Look at Xbox Velocity Architecture」][6] — Xbox Wire、2020年7月14日。4要素とSFSの効果に関するメーカーの説明。

[6]: https://news.xbox.com/en-us/2020/07/14/a-closer-look-at-xbox-velocity-architecture/

<a id="ref-7"></a>7. [Microsoft「XBOX Series S」][7] — Xbox、2026年12月13日閲覧。I/O ThroughputおよびExpandable Storage。

[7]: https://www.xbox.com/en-US/consoles/xbox-series-s

<a id="ref-8"></a>8. [Giovanni Colantonio「Ratchet & Clank: Rift Apart developer breaks down the most impressive tech feats」][8] — Digital Trends、2021年6月16日。フィッツジェラルド氏へのインタビュー。

[8]: https://www.digitaltrends.com/gaming/ratchet-and-clank-rift-apart-interview/

<a id="ref-9"></a>9. [ソニー・インタラクティブエンタテインメント「PS5でUSB拡張ストレージを使用する方法」][9] — PlayStationサポート、2026年12月13日閲覧。

[9]: https://www.playstation.com/ja-jp/support/hardware/ps5-extended-storage/

<a id="ref-10"></a>10. [ソニー・インタラクティブエンタテインメント「PS5にM.2 SSDを取り付ける方法」][10] — PlayStationサポート、2026年12月13日閲覧。対応要件と連続読み込み速度の推奨。

[10]: https://www.playstation.com/ja-jp/support/hardware/ps5-install-m2-ssd/

<a id="ref-11"></a>11. [Microsoft「Manage storage on your Xbox console」][11] — Xbox Support、2026年12月13日閲覧。最適化タイトルのインストール先と、外付けストレージへの保管。

[11]: https://support.xbox.com/en-US/help/Hardware-Network/storage/manage-storage

<a id="ref-12"></a>12. [任天堂「『Nintendo Switch 2』を2025年6月5日に発売」][12] — 任天堂ニュースリリース、2025年4月2日。本体保存メモリーの容量と読み書き速度の説明。

[12]: https://www.nintendo.co.jp/corporate/release/2025/250402.html

<a id="ref-13"></a>13. [任天堂「機能・仕様」][13] — Nintendo Switch 2、2026年12月13日閲覧。UFSと対応microSDカード。

[13]: https://www.nintendo.com/jp/hardware/switch2/specs/index.html

<a id="ref-14"></a>14. [SD Association「The Fastest Memory Card for Mobile Devices」][14] — SD Association、2026年12月13日閲覧。microSD Expressの規格上の転送速度。

[14]: https://www.sdcard.org/cms/wp-content/uploads/2020/11/The_Fastest_MemoryCard_for_MobileDevices.pdf

<a id="ref-15"></a>15. [Wes Davis「Onn microSD Express Card Review: You Get What You Pay for (And It’s Fine)」][15] — IGN、2026年2月6日更新。内蔵ストレージの速度の目安。

[15]: https://www.ign.com/articles/onn-microsd-express-card-review

<a id="ref-16"></a>16. [Peter Glagowski「Ubisoft audio engineer claims Star Wars Outlaws is on a Game-Key Card because of data speed concerns, not cost」][16] — Nintendo Wire、2025年9月5日。特許の記述をもとにした通常のゲームカードの読み出し速度。

[16]: https://nintendowire.com/news/2025/09/05/ubisoft-audio-engineer-claims-star-wars-outlaws-is-on-a-game-key-card-because-of-data-speed-concerns-not-cost/

<a id="ref-17"></a>17. [Digital Foundry「Nintendo Switch 2 final tech specs and system reservations confirmed」][17] — Digital Foundry、2025年5月14日。ファイル展開エンジンの解説。

[17]: https://www.digitalfoundry.net/articles/digitalfoundry-2025-nintendo-switch-2-final-tech-specs-and-system-reservations-confirmed

<a id="ref-18"></a>18. [Digital Foundry「Switch 2 Loading Time Tests: System Storage vs MicroSD Express vs Cartridge」][18] — Digital Foundry、2025年6月。保存先ごとの読み込み時間の計測動画。

[18]: https://www.youtube.com/watch?v=tuxBOAOQV6s

<a id="ref-19"></a>19. [Mark Campbell「Switch 2 Cartridge games are slower than downloads – Tests confirm」][19] — OC3D、2025年6月26日。Digital Foundryによる計測結果を転載。

[19]: https://overclock3d.net/news/storage/switch-2-cartridges-are-slower-than-downloads-tests-confirm/

<a id="ref-20"></a>20. [Robert Bantin氏のBlueskyの投稿][20] — Bluesky、2025年9月4日。

[20]: https://bsky.app/profile/cubusaddendum.bsky.social/post/3lxzsvi6s7c2e

<a id="ref-21"></a>21. [Chris Scullion「Star Wars Outlaws on Switch 2 is a Game-Key Card because of storage speed, not cost, dev says」][21] — VGC、2025年9月5日。Bantin氏の投稿を報道。

[21]: https://www.videogameschronicle.com/news/star-wars-outlaws-on-switch-2-is-a-game-key-card-because-of-storage-speed-not-cost-dev-says/

<a id="ref-22"></a>22. [任天堂「Star Wars Outlaws Gold Edition」][22] — Nintendo公式ストア、2026年12月13日閲覧。Game file size欄。

[22]: https://www.nintendo.com/us/store/products/star-wars-outlaws-gold-edition-switch-2/

<a id="ref-23"></a>23. [Tony「"Final Fantasy"-Director hofft, dass ihr Game Key Cards eines Tages mögen könnt」][23] — JPGAMES.DE、2025年9月25日。浜口直樹氏へのインタビュー。

[23]: https://jpgames.de/2025/09/final-fantasy-director-hofft-dass-ihr-game-key-cards-eines-tages-moegen-koennt/

<a id="ref-24"></a>24. [Chris Scullion「Final Fantasy 7 Remake director: players should accept Switch 2 Game-Key Cards because the issue is speed, not cost」][24] — VGC、2025年9月25日。JPGAMES.DEのインタビューを報道。

[24]: https://www.videogameschronicle.com/news/final-fantasy-7-remake-director-players-should-accept-switch-2-game-key-cards-because-the-issue-is-speed-not-cost/

<a id="ref-25"></a>25. [Alicia Haddick「Why Even Nintendo Is Releasing Games On Game Key Cards」][25] — Kotaku、2026年12月3日。Game Fileの製造費報道と任天堂の回答。回答は本稿で要約。

[25]: https://kotaku.com/nintendo-kirby-world-beyond-game-key-card-physical-media-costs-2001002789

<a id="ref-26"></a>26. [任天堂「『星のカービィ ワールドビヨンド』を2027年3月4日に発売。カービィデザインのJoy-Con 2 も同日発売。」][26] — Nintendo トピックス、2026年12月2日。正式名、発売予定日、パッケージ版の形態。

[26]: https://www.nintendo.com/jp/topics/article/3ec8a6a9-24c5-400d-b280-27c3a92770d6

<a id="ref-27"></a>27. [Microsoft「DirectStorage SDK & API」][27] — DirectX Developer Blog、2026年12月13日閲覧。SDKのリリース一覧。

[27]: https://devblogs.microsoft.com/directx/directstorage-api-downloads/

<a id="ref-28"></a>28. [Microsoft「DirectStorage 1.1 Coming Soon」][28] — DirectX Developer Blog、2022年10月13日。GPU展開とGDeflate。

[28]: https://devblogs.microsoft.com/directx/directstorage-1-1-coming-soon/

<a id="ref-29"></a>29. [Microsoft「DirectStorage 1.2 Available Now」][29] — DirectX Developer Blog、2023年4月18日。HDDでのバッファードI/O。

[29]: https://devblogs.microsoft.com/directx/directstorage-1-2-available-now/

<a id="ref-30"></a>30. [Microsoft「DirectStorage 1.4 and the Game Asset Conditioning Library 1.2 are now available」][30] — DirectX Developer Blog、2026年12月1日。Zstd対応とライブラリの正式公開。

[30]: https://devblogs.microsoft.com/directx/directstorage-1-4-and-the-game-asset-conditioning-library-1-2-are-now-available/

<a id="ref-31"></a>31. [Julian Huijbregts「Ratchet & Clank: Rift Apart PC specs and new features revealed」][31] — PlayStation.Blog、2023年7月18日。最低・推奨動作環境とGPU展開。

[31]: https://blog.playstation.com/?p=382407

<a id="ref-32"></a>32. [Digital Foundry「Ratchet and Clank: Rift Apart PC tech analysis」][32] — Digital Foundry、2023年。HDDでの動作とカットシーンの分析。

[32]: https://www.digitalfoundry.net/articles/digitalfoundry-2023-ratchet-and-clank-rift-apart-pc-tech-analysis

<a id="ref-33"></a>33. [Tom's Hardware「DirectStorage Bug Drops Frame Rates in Ratchet and Clank: Rift Apart」][33] — Tom's Hardware、2023年。発売時の性能低下の報告。

[33]: https://www.tomshardware.com/news/directstorage-bug-destroys-frame-rates-in-ratchet-and-clank-rift-apart

<a id="ref-34"></a>34. [NVIDIA「Release 535 Driver for Windows, Version 537.13 Release Notes」][34] — NVIDIA、2023年8月22日。修正項目4212649。

[34]: https://us.download.nvidia.com/Windows/537.13/537.13-win11-win10-release-notes.pdf

<a id="ref-35"></a>35. [CD PROJEKT RED「Update 2.0」][35] — Cyberpunk 2077公式サイト、2023年9月21日。更新時のPC動作環境に関する案内。

[35]: https://www.cyberpunk.net/en/news/49060/update-2-0

<a id="ref-36"></a>36. [CD PROJEKT RED「Cyberpunk 2077 System Requirements」][36] — CD PROJEKT REDサポート、2026年12月13日閲覧。

[36]: https://support.cdprojektred.com/en/cyberpunk/pc/sp-technical/issue/1556/cyberpunk-2077-system-requirements

<a id="ref-37"></a>37. [Bethesda Softworks「Starfield」][37] — Steam、2026年12月13日閲覧。配信元の掲載した最低動作環境。

[37]: https://store.steampowered.com/app/1716740/Starfield/

----

このブログは、Perplexity、Claude、ChatGPT、Meta Muse の4つのAIの支援を受けて制作しています。この文書は、引用画像を除き、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) で提供しています。
