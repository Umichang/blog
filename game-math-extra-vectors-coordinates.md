---
description: "マス目の盤面で距離・当たり判定・斜め移動・視野を確かめ、位置と向きを仕様書に書くための基準を整理する。「ゲームプランナーが知っておくべき数学」番外編。"
category: tech-foundation-data-assets
difficulty: green
---

# 位置と向きを数で仕様に書く――ゲームプランナーが知っておくべき数学 番外編

「敵が射程10に入ったら反応する」。盤面に駒を置いてみると、10マスなのか、10メートルなのか。駒の中心から測るのか、当たり判定の縁から測るのか。数字を一つ決めただけでは、どのマスで敵が振り向くのかまで決まらない。「正面から60度」や「上に2」も、測り始める向きや軸を決めると、実装する人と同じ盤面を思い浮かべられる。

丸めを扱った[第1回](game-math-01-hits-to-defeat-rounding.md)から、[倍率](game-math-02-additive-vs-multiplicative.md)、[増え方](game-math-03-growth-curves-shapes.md)、[確率](game-math-04-at-least-once-expected-value.md)、[分布](game-math-05-beyond-the-average.md)までの本編5回に続く番外編である。ここでは、位置と向きをエンジンが扱う数の組に置き換え、判定の条件を一つずつ決めていく。

学校では、座標を中学1年、三平方の定理を中学3年で学ぶ。角度と辺の長さの比を結び付ける三角比は高校の数学I、向きと長さを持つ矢印として扱うベクトルは数学Cの範囲である。ここではマス目の盤面一枚から始める。[[1](#ref-1)][[2](#ref-2)][[3](#ref-3)]

## 位置は座標、動きは矢印

架空の盤面を用意する。基準となる点を原点と呼び、そこから右へ進むほど横の数、上へ進むほど縦の数が増える。座標は横、縦の順に書く。自分は原点の (0, 0)、相手は (3, 4) にいる。

自分から相手へ向かうには、横に 3 − 0 ＝ 3、縦に 4 − 0 ＝ 4 だけ進めばよい。「相手の位置 − 自分の位置」と軸ごとに引けば、右に3、上に4進む矢印が出る。逆に「自分の位置 − 相手の位置」と引くと、横は 0 − 3 ＝ −3、縦は 0 − 4 ＝ −4。今度は相手から自分へ向く矢印になる。二つの矢印の長さは同じで、向きが逆である。[[4](#ref-4)]

座標は駒を置く場所、ベクトルはそこからどちらへどれだけ進むかを表せる。たとえば自分が (1, 1) に移れば、同じ相手に向かう矢印は右に 3 − 1 ＝ 2、上に 4 − 1 ＝ 3 に変わる。相手の座標はそのままでも、出発点が変われば矢印も変わる。

## 距離を測り、円の当たりを決める

原点にいる自分と (3, 4) にいる相手の間に、斜めの線を引く。横3マス、縦4マスと、その線で直角三角形ができる。三平方の定理を使うと、斜めの辺の長さを二乗した値は 3 × 3 ＋ 4 × 4 ＝ 9 ＋ 16 ＝ 25。5 × 5 ＝ 25 なので、25の平方根を取ると距離は5マスである。

両方の駒の当たり判定を円にする。自分の半径が2マス、相手が3マスなら、半径の和は5マスなので、この配置で円はちょうど縁が接する。ここでは **中心どうしの距離が、半径の和より小さいときに重なる** と決める。接するだけなら重ならない。相手の半径を4マスに変えると、半径の和が6マスになり、5 ＜ 6 で重なる。接した瞬間にも当たりを出したいゲームなら、その境目を含む仕様にする。

距離を画面に出すなら平方根を取る。大小を比べるだけなら、距離の二乗25と、半径の和の二乗 6 × 6 ＝ 36 を比べても、25 ＜ 36 で同じ判定になる。距離も半径の和も0以上なので、二乗しても大小の順番は変わらない。Unityのマニュアルも、射程と比べるだけなら平方根を省いて計算の手間を減らせると説明している。[[4](#ref-4)]

判定一回の計算に加え、調べる相手を近くにいるものに絞る考え方は、[ゲームの計算予算を扱う記事](game-computation-budget-for-planners.md)で読める。

## 斜めだけ先に着く

1秒間に右へ1マス進む操作と、上へ1マス進む操作を用意する。右だけなら1秒で1マス進む。右と上を同時に入れ、両方の移動をそのまま適用すると、横に1、縦に1だけ進む。斜めの長さの二乗は 1 × 1 ＋ 1 × 1 ＝ 2。2の平方根は約1.414なので、1秒間に約1.41マス、まっすぐより約41%長く進む。

速さをそろえるには、横と縦の数をどちらも矢印の長さで割る。今回なら、それぞれ 1 ÷ 2の平方根 で約0.707。横にも縦にも約0.71マスずつ進み、丸める前の値で計算すると、斜めの長さはちょうど1マスになる。向きを保ったまま矢印の長さを1にすることを **正規化** という。[[4](#ref-4)]

方向キーなら「入力があるときは移動方向の長さを1にそろえ、1秒あたり1マス進む。入力なしなら停止」と書ける。停止中は矢印の長さが0なので、0で割る処理は行わない。

## 正面と背後のあいだに、視野の線を引く

自分が盤面の右を向いたまま、相手を原点から見て右、上、左へと順に置く。自分の向きの矢印と、自分から相手へ伸びる矢印をどちらも長さ1にそろえ、 **向きの重なり具合** を数にしたものが内積である。真正面なら1、真横なら0、真後ろなら−1になる。正面から離れるほど値が小さくなる。[[4](#ref-4)]

右向きのときは、相手へ向かう長さ1の矢印が、右にどれだけ伸びているかを読めばよい。初めの配置では、右に3、上に4伸びる長さ5の矢印だった。長さを1にそろえると、右への伸びは 3 ÷ 5 ＝ 0.6、上への伸びは 4 ÷ 5 ＝ 0.8。右向きとの重なりは0.6である。

視野を「左右を合わせた開き」として決めると、境目は次のようになる。表の近似値は読み取り用で、判定には丸める前の値を使う。

| 視野の開き（全体） | 正面から片側の角度 | 内積の境目 |
| --- | --- | --- |
| 180度 | 90度 | 0 |
| 120度 | 60度 | 0.5 |
| 90度 | 45度 | 約0.71 |
| 60度 | 30度 | 約0.87 |

内積が境目以上なら視野の内側で、境目ちょうども含める。内積0.6の相手は、視野120度なら 0.6 ≥ 0.5 で内側、90度なら境目に届かず外側になる。「正面から左右60度」と「視野全体で60度」では、同じ相手の判定が変わる。自分と相手の中心が同じ位置に来たときは、相手への矢印の長さが0になって向きを決められない。この例では視野を判定できない場合として扱う。

下の盤面は、自分 (0, 0)、相手 (3, 4)、右向き、視野120度から始まる。相手をその場に置いたまま、視野だけを90度に変えると、円の重なりや距離を保ったまま、視野の判定だけが切り替わる。

<div style="width: 100%; margin: 1.5rem 0;">
  <iframe
    src="apps/math/vectors-and-distance.html"
    title="座標・距離・視野を確かめる盤面と単位換算"
    loading="lazy"
    height="1650"
    style="display: block; width: 100%; border: 0;">
  </iframe>
</div>

[別ページで開く](apps/math/vectors-and-distance.html)

## エンジンを変えると「上に2」の数字も変わる

Unityで、原点から右に1、上に2、前に3進んだ位置を、Unreal Engineでも再現する。両エンジンは左手系と呼ばれる座標の取り方を採用しているが、同じ向きに付ける軸名と、1単位の長さが異なる。Unityの基本単位は1メートル、Unreal Engineは1センチメートルである。[[5](#ref-5)][[6](#ref-6)]

| 向き | Unityの正の軸 | Unreal Engineの正の軸 |
| --- | --- | --- |
| 前 | +Z | +X |
| 右 | +X | +Y |
| 上 | +Y | +Z |

Unityの軸は、公式APIの前、右、上を表す `Vector3.forward`、`Vector3.right`、`Vector3.up` で確認できる。[[7](#ref-7)][[8](#ref-8)][[9](#ref-9)]

原点と前・右・上の基準をそろえて換算すると、Unityでの右1メートル、上2メートル、前3メートルは、それぞれ右100センチメートル、上200センチメートル、前300センチメートル。Unreal EngineのX、Y、Z順では (300, 100, 200)、つまり前300、右100、上200となる。

段差の上にいる相手に向かって、地上の駒を水平に振り向かせたいこともある。このときは、相手の位置から自分の位置を引いた矢印を作ってから、上下の差だけを0にする。UnityならY、Unreal EngineならZを0にする。相手が真上か真下にいて残りの差も0なら、地上で向く方向は決まらない。[[4](#ref-4)][[6](#ref-6)]

## 仕様書に、盤面を再現できる基準を書く

- 単位と軸を決める。メートル、エンジンの単位、マスのどれか。どこを原点にし、どちらに進むと数が増えるか。エンジン上の「上」がどの軸かも書く。
- 距離の起点と終点を決める。「射程10マス」なら、自分の中心から相手の中心までか、当たり判定の縁までか。ちょうど10マスを含むかも書く。
- 円の接触をどう扱うかを決める。たとえば「中心間の距離が半径の和より小さいときに重なる」と書けば、縁が触れるだけの配置を区別できる。
- 視野の開きと基準を決める。「自分の正面から左右60度ずつ（全体120度）。境目を含む。同じ位置では判定しない」と書けば、左右の幅と例外がそろう。
- 斜め入力の扱いを決める。たとえば「方向キーの入力があるときは長さを1にそろえる。入力なしでは移動しない」と書く。

Excelで検算するときは、自分の横・縦をA2、B2、相手の横・縦をA3、B3に置く。距離は一般形で `=SQRT((x2-x1)^2+(y2-y1)^2)`、ここでのセル参照は `=SQRT((A3-A2)^2+(B3-B2)^2)` となる。二乗の和は `=SUMXMY2(A3:B3,A2:B2)`。初めの配置なら結果は順に5と25である。[[10](#ref-10)][[11](#ref-11)]

内積から正面との角度を確かめる式は `=DEGREES(ACOS(内積の値))`。たとえば `=DEGREES(ACOS(0.5))` は60度で、視野全体120度の片側の境目と一致する。[[12](#ref-12)][[13](#ref-13)]

***

## References

<a id="ref-1"></a>1. [文部科学省「中学校学習指導要領（平成29年告示）解説 数学編」][1] — 文部科学省、2017年7月。第2章の第1学年「C 関数」と第3学年「B 図形」。

[1]: https://www.mext.go.jp/component/a_menu/education/micro_detail/__icsFiles/afieldfile/2019/03/18/1387018_004.pdf

<a id="ref-2"></a>2. [文部科学省「高等学校学習指導要領（平成30年告示）解説 数学編 理数編」][2] — 文部科学省、2018年7月。数学I「図形と計量」。

[2]: https://www.mext.go.jp/content/20260115-mxt_kyoiku02-100002620_04.pdf#page=50

<a id="ref-3"></a>3. [内閣府「新学習指導要領における高等学校数学等について」][3] — 第2回 数理・データサイエンス・AI教育プログラム認定制度検討会議 参考資料2、2019年12月3日。

[3]: https://www8.cao.go.jp/cstp/ai/suuri/r1_2kai/sanko2.pdf

<a id="ref-4"></a>4. [Unity Technologies「Moving objects with the Vector classes」][4] — Unity 6.6 User Manual。

[4]: https://docs.unity.com/en-us/engine/6000.6/manual/scripting/programming-math/unity-engine-math/vectors

<a id="ref-5"></a>5. [Epic Games「Frequently Asked Questions」][5] — Unreal Engine Documentation。Unityから移行する開発者向けのFAQ。

[5]: https://dev.epicgames.com/documentation/en-us/unreal-engine/unity-to-unreal-engine-frequently-asked-questions-faq

<a id="ref-6"></a>6. [Epic Games「Coordinate System and Spaces」][6] — Unreal Engine Documentation。

[6]: https://dev.epicgames.com/documentation/en-us/unreal-engine/coordinate-system-and-spaces-in-unreal-engine

<a id="ref-7"></a>7. [Unity Technologies「forward」][7] — Unity 6.6 Script Reference、Vector3。

[7]: https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/vector3/forward

<a id="ref-8"></a>8. [Unity Technologies「right」][8] — Unity 6.6 Script Reference、Vector3。

[8]: https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/vector3/right

<a id="ref-9"></a>9. [Unity Technologies「up」][9] — Unity 6.6 Script Reference、Vector3。

[9]: https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/vector3/up

<a id="ref-10"></a>10. [Microsoft「SQRT 関数」][10] — Microsoft サポート。

[10]: https://support.microsoft.com/ja-jp/excel/functions/sqrt-function

<a id="ref-11"></a>11. [Microsoft「SUMXMY2 関数」][11] — Microsoft サポート。

[11]: https://support.microsoft.com/ja-jp/excel/functions/sumxmy2-function

<a id="ref-12"></a>12. [Microsoft「ACOS 関数」][12] — Microsoft サポート。

[12]: https://support.microsoft.com/ja-jp/excel/functions/acos-function

<a id="ref-13"></a>13. [Microsoft「DEGREES 関数」][13] — Microsoft サポート。

[13]: https://support.microsoft.com/ja-jp/excel/functions/degrees-function

----

このブログは、Perplexity、Claude、ChatGPT、Meta Muse の4つのAIの支援を受けて制作しています。この文書は、引用画像を除き、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) で提供しています。
