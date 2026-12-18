---
title: WARABI Hand：柔軟外装と触覚を有する手繋ぎのための5指ハンド
summary: 人の皮膚を模した柔らかい多層ゴム外装と各指リンクの力覚センサを備えた、触り心地よく人と手を繋ぐための5指ロボットハンドの開発。
aliases:
  - /projects/robotic-hand/
date: "2024-05-14"
featured: true
profile: false

# Optional external URL for project (instead of project page).
external_link: ""

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  filename: figs/video1.jpg
  video: figs/video1.mp4
  caption: 5指ロボットハンド WARABI Hand
  focal_point: Smart

url_code: ""
url_pdf: ""
url_slides: ""
url_video: ""

slides: ""
---

## 研究背景
ロボットが人と手を繋ぐには、ハンドに次の3つの機能が求められます。

- **触り心地のよい外装**：柔らかく変形することで接触圧を分散させ、適度な摩擦がある
- **接触状態の推定**：人の手の形に合わせて握れる
- **包み込む握り**：4指と母指を対向させて人の手を包める

本研究で開発したWARABI Handは、人と同程度のサイズのハンド(約320g)にこれらの機能をすべて収めることで、既存のロボットにそのまま取り付けられるようにしました。
名前は **W**arm-hearted・**A**nthropomorphic・**R**ubber skin・**A**nshin・Adjusta**B**le to human・**I**ntimate touch の頭文字で、わらび餅のような触り心地をコンセプトにしています。

<img src="figs/fig1.png" alt="" style="width: 80%; height: auto;">

## 人の皮膚を模した柔軟多層ゴム外装
人の皮膚は、表面に近い層ほど硬く、表面はべたつかずに適度な摩擦があります。これにならい、ゴムを重ねた2層構造の外装を作りました。

- **柔らかい肉質**：指腹にはごく柔らかいウレタンゴムを入れて接触圧を分散させ、その周りと指の背側をやや硬いウレタンゴムで覆って形状を保持
- **べたつかない表皮**：肉質のべたつきを抑えるため、表面を薄くラテックスでコーティング

<img src="figs/fig2.png" alt="指リンクの断面と外装の多層構造" style="width: 70%; height: auto;">

外装は3Dプリントした型で次のように作ります。

- **a.** 指の背側の肉質を型で成形する
- **b.** 指腹側の肉質を型で成形する（2種類のゴムを順に固める）
- **c.** 力覚センサと肉質を指の各リンクの骨格に接着する
- **d.** 組み立てた指をラップフィルムで包む
- **e.** 液状ラテックスに浸して乾かす

<img src="figs/fig3.png" alt="柔軟外装の製作手順" style="width: 90%; height: auto;">

## 力覚センサによる接触検知
人の手を握るときは掌に近い部分から先に力がかかり、指先に力がかかれば指が十分に曲がったと判断できます。そこで、どの部位にどれだけ力がかかっているかを知るため、**各指リンクの腹側に力覚センサ**を配置しました。

- **外装越しに測れるフィルム型センサ**：光を使う近接センサは不透明な外装を透過できないため、圧力で抵抗値が変わるフィルム状の力覚センサ（FSR）を採用。4指に3個、母指に2個の計14個を搭載し、配線は指の内部に通して指の細さを維持
- **力をセンサに集める突起付き樹脂板**：センサと外装の間に樹脂板を挟み、外装にかかった力をセンサの直上に集中。人が指を載せた程度（約20g）のやさしい接触も計測可能
- **指先が触れたら曲げるのを止める**：いずれかのセンサに1.04g以上の力がかかると接触とみなし、指先のセンサが反応した時点で指の屈曲を停止。必要以上の力で握り込むのを防止

<img src="figs/sensor_layout.png" alt="各指リンクへの力覚センサの配置" style="width: 70%; height: auto;">

## 人・物体との接触実験
WARABI HandをSEED-Noid R7（THK）の左手首に装着し、センサ値に基づいて次の5種類の動作を行いました。

- **前腕を掴む**：人の前腕に触れたことを検知し、指先が反応するまで指を曲げて把持
- **指を組む**：人が手を重ねると指の間を広げて指を組み、そのまま人を前方へエスコート
- **握手**：差し出したハンドに人が手を合わせると握り返し、上下に振って握手
- **紙を拾う**：机上の紙を母指で押さえながら指を曲げ、摩擦で巻き込むように把持
- **ボトルを受け渡す**：手に載せられたペットボトルを握って振り、人が引っ張ると手を開いて手渡し

<video width="90%" controls>
  <source src="figs/video2.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

いずれの動作でも、センサが反応した時点で指の屈曲を止めることで、人や物体を必要以上の力で握らずに済むことを確認しました。

## 関連論文

1. 中根葵, 矢野倉伊織, 長谷川峻, 小島邦生, 岡田慧, 稲葉雅幸: 接触面に合わせて変形可能な柔軟被覆と触覚を有する手繋ぎのための五指ロボットハンドの開発. *日本ロボット学会学術講演会*, 1E3-05, 2023.
2. **A. Nakane**, I. Yanokura, S. Hasegawa, N. Yamaguchi, K. Kojima, K. Okada, M. Inaba: [WARABI Hand: Five-fingered Robotic Hand with Flexible Skin and Force Sensors for Social Interaction](https://doi.org/10.1109/ICRA57147.2024.10610697). *IEEE International Conference on Robotics and Automation (ICRA)*, pp.18120-18126, 2024.
