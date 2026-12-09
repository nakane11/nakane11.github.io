---
title: 指側面の近接・力覚で握り状態を推定する5指ハンド
summary: 指側面の近接覚・力覚センサから人の握り方を推定し、繋ぎ方を切り替えて手を繋ぐ5指ロボットハンドの開発。
date: "2023-06-28"
featured: false
profile: false

# Optional external URL for project (instead of project page).
external_link: ""

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  filename: figs/video1.jpg
  video: figs/video1.mp4
  caption: 貝殻繋ぎと握手の判定
  focal_point: Smart

url_code: ""
url_pdf: ""
url_slides: ""
url_video: ""

slides: ""
---

## 研究背景
人同士の接触にはストレスを和らげる効果があり、人とロボットの手繋ぎでも同様の効果が確かめられています。しかし従来の手繋ぎロボットの多くは、グリッパなどの簡単なハンドで人の手を握っていました。人の手に近いハンドで繋げば、感触が人同士に近づき、効果も大きくなると期待できます。

手繋ぎのためのハンドには、次の3つが必要だと考えました。

- **人と同じ握り方ができる**：5指を持ち、人同士と同じ繋ぎ方ができる
- **相手に合わせて握り返せる**：人の握り方を捉え、それに合わせて握り返す
- **ロボットに簡単に載せられる**：小型・軽量で、様々なロボットに取り付けられる

そこで、指の側面に近接センサと力センサを搭載した5指ハンドを開発しました。アクチュエータは6個、重さは0.31kgです。

## 2種類の手の繋ぎ方
ハンドは、代表的な手の繋ぎ方である「握手」と「貝殻繋ぎ」に対応します。

- **握手**：互いの掌を直角に合わせ、親指と人差し指の間に相手の手を挟む。動かせる範囲が広く、体格差のある相手とも繋ぎやすい
- **貝殻繋ぎ**：互いの掌を平行に合わせ、指を互い違いに組む。接触面積が大きくずれにくいが、互いが離れて腕の角度が大きくなると掌が離れやすい

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-end;">
  <figure style="width: 25%; margin: 0;">
    <img src="figs/shake.jpg" alt="握手（上：人同士、下：ハンドと人）" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">握手</figcaption>
  </figure>
  <figure style="width: 25%; margin: 0;">
    <img src="figs/shell.jpg" alt="貝殻繋ぎ（上：人同士、下：ハンドと人）" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">貝殻繋ぎ</figcaption>
  </figure>
</div>

## 手繋ぎのためのハンド機構
ハンドは人の左手を模した5指で、指の長さは約80mm、太さは約17.5mmと人の指に近い大きさです。

- **指の開閉（内転・外転）**：親指以外の各指をモータで独立に±32°開閉する。関節の遊びにより、相手の指の太さに合わせて隙間が調整される
- **指の曲げ伸ばし（屈曲・伸展）**：指内部の紐をプーリで巻き取って曲げ、緩めるとばねで伸びる。劣駆動機構により4指を1つのモータで動かし、1本が相手の手に当たって止まっても他の指は曲がり続ける
- **親指のリンク機構**：1つのモータで四節リンクを駆動し、相手の手の形に合わせて2つの関節を曲げる

<div style="display: flex; gap: 2%; justify-content: center; align-items: center;">
  <figure style="width: 22%; margin: 0;">
    <img src="figs/underactuated.png" alt="4指を1つのモータで曲げる劣駆動機構の紐の経路" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">劣駆動機構</figcaption>
  </figure>
  <figure style="width: 58%; margin: 0;">
    <img src="figs/thumb.png" alt="親指の四節リンク機構の動作" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">親指のリンク機構</figcaption>
  </figure>
</div>

## 指側面の近接覚・力覚
手繋ぎでは、人の指がロボットの指の間に入ります。そこで各指の側面に、近接センサ（VCNL4040）と力センサ（HSFPAR003A）を載せた基板を取り付けました。近接センサは赤外線の反射で人の指を捉え、力センサは0.01N程度の力の変化を検出できます。

持ち手には半球状の突起が2つあり、溝付きの爪を付けたグリッパで把持すると、ハンドがずれずに固定されます。爪を付けるだけで様々なロボットに着脱できます。

<div style="display: flex; gap: 2%; justify-content: center; align-items: center;">
  <figure style="width: 25%; margin: 0;">
    <img src="figs/board.jpg" alt="指側面のセンサ基板と取り付け位置" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">指側面のセンサ基板</figcaption>
  </figure>
  <figure style="width: 60%; margin: 0;">
    <img src="figs/system.png" alt="ハンドとロボットのハードウェア構成" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">ハードウェア構成</figcaption>
  </figure>
</div>

## 握り状態の推定と握り返し
ハンドは次の流れで手を繋ぎます。

1. **手繋ぎの開始を検知**：どの指の近接センサが反応したかで、握手か貝殻繋ぎかを判定する
2. **同じ繋ぎ方で握り返す**：握手なら指を閉じて、貝殻繋ぎなら指の間を広げて曲げる
3. **手繋ぎの終了を検知**：人が握る力を緩めたことを力センサで捉え、指を開く

下図は繋ぎ方を判定したときの近接センサの値です（①握り始め、②判定）。握手では人差し指の側面のセンサが、貝殻繋ぎでは人差し指以外の指の間のセンサが大きく反応します。

<div style="display: flex; gap: 2%; justify-content: center; align-items: center;">
  <figure style="width: 45%; margin: 0;">
    <img src="figs/prox_shake.png" alt="握手を判定したときの近接センサ値" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">握手（近接センサ）</figcaption>
  </figure>
  <figure style="width: 45%; margin: 0;">
    <img src="figs/prox_shell.png" alt="貝殻繋ぎを判定したときの近接センサ値" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">貝殻繋ぎ（近接センサ）</figcaption>
  </figure>
</div>

手を離す動きは、力センサの値の約2秒間の移動平均が、握り返した直後から閾値以上変化したときに検知します。貝殻繋ぎで見られる細かい振動も、移動平均で抑えられます。

<div style="display: flex; gap: 2%; justify-content: center; align-items: center;">
  <figure style="width: 45%; margin: 0;">
    <img src="figs/force_shake.png" alt="握手を終了したときの力センサ値" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">握手（力センサ）</figcaption>
  </figure>
  <figure style="width: 45%; margin: 0;">
    <img src="figs/force_shell.png" alt="貝殻繋ぎを終了したときの力センサ値" style="width: 100%; height: auto;">
    <figcaption style="text-align: center; font-size: 0.9em;">貝殻繋ぎ（力センサ）</figcaption>
  </figure>
</div>

本ハンドは「[ロボットによる手繋ぎ誘導システム]({{< relref "/projects/hand-guidance-system" >}})」の案内実験にも用いられました。

## 関連論文

- 中根葵, 長谷川峻, 矢野倉伊織, 真壁佑, 山口直也, 岡田慧, 稲葉雅幸: 指側面の近接・力覚で人の手の握り状態を推定する五指ハンドの開発と手繋ぎ動作の実現. *日本機械学会ロボティクス・メカトロニクス講演会2023*, 1A1-C16, 2023.