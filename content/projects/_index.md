---
title: 'プロジェクト'
date: 2024-05-19
type: landing

cascade:
  reading_time: false

# Page sections
sections:
  - block: markdown
    content:
      title: "研究プロジェクト"
    design:
      text_align: left

  # ハンドの系譜図。タイルの並び・ラベル・矢印の文言はここで編集する
  # スマートフォンでは図にせず、各ページの date が新しい順にタイルを並べる
  # （レイアウトは layouts/_partials/hbx/blocks/project-lineage/block.html）
  - block: project-lineage
    content:
      hands:
        title: "手繋ぎのための5指ハンド：外装・触覚センサの進化と小型化"
        tag: {text: "ワイヤ駆動", kind: wire}
        items:
          - page: /projects/grip-recognition-hand
            years: "2023"
            labels:
              - {text: "近接センサ＋力センサ｜指側面", kind: sensor}
              - {text: "指幅17.5mm", kind: size}
          - page: /projects/warabi-hand
            years: "2023–2024"
            labels:
              - {text: "感圧センサ14個｜指腹", kind: sensor}
              - {text: "指幅16.5mm", kind: size}
              - {text: "柔軟ゴム外装", kind: exterior}
          - page: /projects/tactile-handholding-hand
            years: "2024–2026"
            labels:
              - {text: "感圧センサ32個｜指腹・指側面", kind: sensor}
              - {text: "指幅10.2mm", kind: size}
              - {text: "布＋ゴムの柔軟外装", kind: exterior}
      application:
        title: "応用：手繋ぎで案内"
        link_label: "ハンドを搭載"
        items:
          - page: /projects/hand-guidance-system
            years: "2022–2023"
      derived:
        title: "派生：手だけのロボットへ"
        link_label: "前腕以外をなくす"
        step_label: "前腕もなくす"
        items:
          - page: /projects/forearm-hand-robot
            years: "2024–2025"
            labels:
              - {text: "空気圧", kind: air}
          - page: /projects/hand-locomanipulation
            years: "2025"
      hug:
        title: "ハグロボット"
        items:
          - page: /projects/umoru
            years: "2024–2025"
            labels:
              - {text: "ワイヤ駆動", kind: wire}
              - {text: "空気圧", kind: air}
---
