---
title: "Androidの外部ディスプレイ出力（ミラーリング）整理：DP Alt ModeとDisplayLinkの仕様・対応機種"
date: "2026-11-29"
description: "開発中のアプリ検証やイベント・会場での外部モニター出力に向けて、Androidスマホ・タブレットの有線／無線ミラーリング方式（DisplayPort Alt Mode / DisplayLink / Smart View / Google Cast）、対応・非対応機種の違い、DRMやPresentation APIの技術的制約を整理した技術メモ。"
tags: ["Android", "DisplayPort Alt Mode", "DisplayLink", "Samsung DeX", "ミラーリング", "個人開発"]
---

# Androidの外部ディスプレイ出力（ミラーリング）整理：DP Alt ModeとDisplayLinkの仕様・対応機種

## 1. 概要・要約（TL;DR）

開発中のアプリ検証やイベント・会場での外部モニター出力にあたり、Androidスマートフォン・タブレットから外部ディスプレイへ画面出力する手段と端末ごとの制約を整理した。

- **最も低遅延・安定しているのは「DisplayPort Alt Mode（DP Alt Mode）」による有線接続**: USB Type-Cポートが映像出力に対応していれば、USB-C → HDMI変換ケーブル1本でWi-Fi不要・低遅延の出力が可能（100円ショップ等の充電専用ケーブルは不可）。
- **USB-Cポートの形状が同じでも、端末によってDP Alt Modeの対応可否が分かれる**: Galaxy Tab Sシリーズ（無印 / + / Ultra）やLenovo Legion Tab、Xiaomi Pad 7シリーズ等は対応しているが、**Galaxy Tab FEシリーズ（USB 2.0仕様）やGoogle Pixel Tablet（Tensor G2世代で無効化）は有線映像出力に非対応**。
- **映像出力非対応端末で有線出力したい場合は「DisplayLink」を使う**: 公式アプリ「DisplayLink Presenter」（`MediaProjection` API）＋専用チップ内蔵アダプタにより、USBデータ通信経由でミラーリングが可能。ただしアダプタが高価（8,000円〜20,000円程度）で、遅延・CPU負荷・`Presentation` API非対応などの制約がある。

### 出力方式の比較サマリー

| 出力方式 | 接続形態 | 遅延・安定性 | 端末側の要件 | DRM（動画配信） | `Presentation` API（別画面描画） | 主な用途・備考 |
| :--- | :---: | :---: | :--- | :---: | :---: | :--- |
| **DP Alt Mode** | 有線 (USB-C) | ◎ 低遅延・安定 | ポートが映像出力対応 (USB 3.x等) | ○（HDCP対応時） | ○ 対応 | イベント出力・開発検証の第一選択 |
| **DisplayLink** | 有線 (USB-C/A) | △ コンマ数秒の遅延 | USB Host (OTG) + 専用アプリ | × 非対応 | × 非対応 | Pixel Tablet / FE等の非対応端末向け救済策 |
| **Miracast / Smart View** | 無線 (Wi-Fi Direct) | △ 環境依存 | Galaxy等の対応端末 | × 原則不可 | ○/△（端末仕様による） | ケーブルレスで手軽に映したい場合 |
| **Google Cast** | 無線 (Wi-Fi) | △ 環境依存 | Chromecast対応端末 / 同一Wi-Fi | ○/△（アプリによる） | ×（キャスト専用UI別） | Pixel Tablet等のMiracast非対応端末向け |

### 方式選定フロー

```mermaid
flowchart TD
    Start["Android端末を外部モニターに出力したい"] --> NeedWired{"有線接続が必要か？<br>(低遅延・Wi-Fiなし会場等)"}
    NeedWired -->|No| WirelessCheck{"端末がMiracast対応か？<br>(Galaxy等)"}
    WirelessCheck -->|Yes| SmartView["Smart View / Miracast<br>(Chromecast時はラボ設定有効化)"]
    WirelessCheck -->|No| GoogleCast["Google Cast<br>(Pixel Tablet等)"]
    NeedWired -->|Yes| DPCheck{"端末のUSB-Cが<br>DP Alt Mode対応か？"}
    DPCheck -->|Yes| DPCable["USB-C → HDMI 変換ケーブル<br>(GalaxyはDeXをミラーリングに切替)"]
    DPCheck -->|No| DisplayLink["DisplayLink Presenter + 専用アダプタ<br>(※Presentation API / DRM非対応)"]
```

---

## 2. 対象環境・前提条件

- **調査・整理日**: 2026年11月29日
- **想定ユースケース**:
  - 開発中のAndroid / KMPアプリ（スコアボード表示など）の動作検証
  - イベント・競技会場等での外部大型モニター／プロジェクターへの画面出力
- **検証・確認対象端末の例**:
  - スマートフォン: Samsung Galaxy S22（SCG13）、Google Pixel 8以降
  - タブレット: Samsung Galaxy Tab S11 / S10+ / S10 FE、Lenovo Legion Tab / Idea Tab Pro Gen 2、Xiaomi Pad 7 / 7 Pro、Google Pixel Tablet

---

## 3. Android端末の外部ディスプレイ出力の基本（有線・無線）

### 3.1 有線接続（DisplayPort Alt Mode / DP Alt Mode）

USB Type-Cポートが **DisplayPort Alternate Mode（DP Alt Mode）** に対応している端末であれば、USB-C → HDMI変換ケーブル（またはハブ）を1本繋ぐだけで、Wi-Fi環境不要かつ低遅延で外部モニターへミラーリング出力できる。

- **ケーブル選定の注意点**:
  - 映像伝送にはUSB 3.1/3.2以上のデータ線やAlt Mode信号線が必要なため、**100円ショップ等で売られている充電専用ケーブルやUSB 2.0専用ケーブルでは映像が出力できない**。必ず「映像出力対応（DP Alt Mode対応 / 4K60Hz対応等）」と明記されたケーブル・アダプタを使用する。

#### Samsung Galaxyシリーズ（例：Galaxy S22 / SCG13）での注意点

Galaxyのハイエンド端末はDP Alt Modeに対応しているが、外部モニターへ有線接続した際に通常の画面ミラーリングではなく、PCデスクトップ風のUIである **「Samsung DeX」が自動起動する** 場合がある。

イベント等でスマホ画面をそのまま大きく映したい（通常のミラーリングを行いたい）場合は、以下のいずれかで切り替える。

1. **クイック設定パネルから切り替える**:
   - 画面上部からクイック設定パネルを開き、**「DeX」** アイコンをタップしてオフにする。
2. **設定アプリから切り替える**:
   - **「設定」＞「接続デバイス」＞「Samsung DeX」＞「接続済みのディスプレイ」** を開き、出力モードを **「ミラーリング」** に変更する。

### 3.2 無線接続（Smart View / Miracast / Google Cast）

ケーブルが使えない環境では無線ミラーリングを利用するが、端末メーカーによって対応プロトコルが異なる。

- **Galaxy端末（Smart View / Miracast）**:
  - クイック設定パネルの **「Smart View」** から、Miracast対応モニターやFire TV Stick等へ画面をそのままミラーリングできる。
  - **Chromecastへ画面全体を映す場合**: デフォルトでは接続先として表示されないことがあるため、Smart Viewの設定メニュー ＞ **「ラボ」** ＞ **「Chromecastをサポート」** を有効化する。
- **Pixel端末（Google Cast）**:
  - PixelシリーズはMiracastに非対応のため、Chromecast built-in機器やGoogle TV / ChromecastデバイスへGoogle Castで画面をキャストする。

### 3.3 著作権保護（DRM / HDCP）の制約

Netflix、Amazonプライム・ビデオ、TVerなどの著作権保護（DRM）がかかった動画配信アプリを再生する場合、外部出力経路が **HDCP（High-bandwidth Digital Content Protection）** の要件を満たしていないと、**音声のみ流れて映像が真っ暗になる**（または再生エラーとなる）。

- HDCP非対応の安価な変換アダプタや、多くの無線ミラーリング・ソフトウェアキャプチャ経由では視聴できない点に注意が必要。

---

## 4. 有線ミラーリング（DP Alt Mode）対応・非対応のAndroidタブレット

USB Type-Cポートは物理形状が共通であるため見た目では判別できないが、内蔵コントローラやSoC・カーネル側の有効化状況によってDP Alt Modeの可否が大きく分かれる。

### 4.1 主な有線映像出力（DP Alt Mode）対応モデル

| メーカー / シリーズ | 主なモデル例 | USB仕様・特徴 | 注意点・備考 |
| :--- | :--- | :--- | :--- |
| **Samsung Galaxy Tab S** | Galaxy Tab S11 / S10+（無印 / + / Ultra） | USB 3.2対応、Sペン付属、Samsung DeX対応 | **廉価版のFEシリーズ（Galaxy Tab S10 FE等）はUSB 2.0仕様のため非対応** |
| **Lenovo Legion Tab / Idea Tab Pro** | Legion Tab（8.8インチ）<br>Idea Tab Pro Gen 2（13インチ） | USB 3.2 DP-Out対応 | Legion TabのデュアルUSB-Cポート搭載モデルは、片方で映像出力しながらもう片方で充電可能 |
| **Xiaomi Pad 7** | Xiaomi Pad 7 / Xiaomi Pad 7 Pro | USB 3.2 Gen 1 による映像出力対応 | 廉価モデルや旧世代（Redmi Pad等）はUSB 2.0で非対応のものが多いため型番要確認 |

### 4.2 Google Pixel Tablet が有線出力できない理由と代替策

Google Pixel Tablet（Tensor G2世代）は、スペック上 **USB 3.2 Gen 1** ポートを備えている。しかし、**ハードウェア・カーネルレベルでDP Alt Modeが有効化されておらず、USB-C → HDMIケーブル直結による有線映像出力には非対応** となっている（USB-Cからの映像出力がサポートされたPixel 8以降のスマートフォンとは仕様が異なる）。

また、Pixel Tabletは **Miracastにも非対応** であるため、外部モニターへ画面を映したい場合の選択肢は以下の2つに限られる。

1. **Google Cast（無線）** を使う（Chromecastデバイスや対応テレビ＋Wi-Fi環境が必要）。
2. 後述する **DisplayLink（有線）** を使う。

---

## 5. 映像出力非対応端末で有線ミラーリングする手段「DisplayLink」

端末側がDP Alt Modeに非対応であっても、Synaptics社の仮想グラフィック技術 **「DisplayLink」** を利用すれば、通常のUSBデータ通信経由で外部モニターへの有線出力が可能になる。

### 5.1 仕組み

DisplayLinkはハードウェアの映像信号線（Alt Mode）を使わず、以下のソフトウェア＋専用チップの連携で映像を出力する。

```mermaid
flowchart LR
    A["Android OS<br>(MediaProjection API)"] -->|画面キャプチャ・圧縮| B["DisplayLink Presenter<br>(Android公式アプリ)"]
    B -->|USB 2.0 / 3.0<br>通常データ通信| C["DisplayLink内蔵アダプタ<br>(専用チップ)"]
    C -->|映像・音声信号へ復元| D["外部モニター<br>(HDMI等)"]
```

1. Android公式アプリ **「DisplayLink Presenter」** が、OSの画面共有機能（`MediaProjection` API）を用いて端末の画面をキャプチャ・圧縮する。
2. 圧縮した映像データを、通常のUSBデータ通信（USB 2.0 / 3.0）として外部アダプタへ転送する。
3. アダプタ内蔵の **DisplayLink専用チップ** が受信データをHDMI映像・音声信号に復元し、モニターへ出力する。

### 5.2 メリット

- **非対応端末でも有線出力が可能**: Pixel TabletやGalaxy Tab FEシリーズなど、DP Alt Mode非対応の端末でもUSB Host（OTG）機能があれば機種を問わず有線ミラーリングできる。
- **給電しながらの長丁場運用が可能（ドック構成時）**: USB PD給電対応のドッキングステーション型を選べば、充電しながら長時間出力する構成を組める（※端末側のUSB Hostモード仕様によっては給電が制限される場合があるため、利用端末での実機確認が必要）。

### 5.3 デメリット・技術的制約

アプリ開発やイベント運用の現場で採用する際は、以下の制約を把握しておく必要がある。

1. **アダプタが高価**:
   - 変換ケーブル単体ではなく専用チップ内蔵ハードウェアが必要なため、アダプタ単体で **8,000円〜20,000円程度** かかる（代表メーカー：WAVLINK、StarTech、ACASISなど）。
   - ※USB-A端子のDisplayLink製品であっても、USB-C変換アダプタを挟めばUSB-C端末で利用可能。
2. **遅延・CPU/バッテリー負荷**:
   - ソフトウェア側で画面キャプチャとエンコードを行うため、**コンマ数秒の遅延** とCPU・バッテリー負荷が発生する。スコアボードやプレゼン資料の表示であれば実用範囲だが、タイミングがシビアなゲーム用途などには不向き。
3. **DRM（著作権保護コンテンツ）非対応**:
   - `MediaProjection` APIによる画面キャプチャの仕組み上、DRM保護された動画配信アプリ等の映像は黒画面になり映らない。
4. **マルチディスプレイAPI（`Presentation`）非対応**:
   - Android OSからは物理的な外部ディスプレイ接続ではなく「画面録画（スクリーンキャスト）」として扱われる。
   - そのため、アプリ側で `android.app.Presentation` クラスを使って「端末側には操作パネル、外部モニター側には別レイアウトのスコアボードだけを描画する」といったマルチディスプレイ制御はできず、**端末画面のそのままのミラーリングのみ** となる。

---

## 6. 一次情報・公式リファレンス

1. **Android Developers 公式ドキュメント**
   - [Media projection | Android Developers](https://developer.android.com/media/grow/media-projection)
     - DisplayLink Presenter等が画面キャプチャに利用する `MediaProjection` API の公式ガイド。
   - [Presentation | Android Developers](https://developer.android.com/reference/android/app/Presentation)
     - 物理的な外部ディスプレイ接続時に専用ウィンドウを描画するための `Presentation` クラスリファレンス。
   - [Multi-display | Android Developers](https://developer.android.com/guide/topics/ui/multi-window/multi-display)
     - Androidにおけるマルチディスプレイの仕組みと設計ガイド。
2. **DisplayLink（Synaptics）公式サポート**
   - [DisplayLink Support Portal](https://support.displaylink.com/)
     - Android向け DisplayLink Presenter の動作要件（Android 5.0以降・USB Host / OTG対応）、DRM制限、給電に関する公式ナレッジベース。

---

## 7. 未解決事項・今後の課題

- [ ] **DisplayLink + PD給電ドックの実機検証**: Pixel Tablet等の対象端末において、USB Hostモード動作中にUSB PDパススルー給電が安定して機能するか（端末側仕様で充電不可にならないか）を実機で確認する。
- [ ] **イベント会場向け機材の選定**: 競技場・イベント会場でのスコアボード出力用に、DP Alt Mode対応タブレット（Galaxy Tab S系 / Legion Tab / Xiaomi Pad 7等）をメイン機として採用するか、既存タブレット＋DisplayLinkで運用するかのコスト・安定性比較。
- [ ] **`Presentation` API 対応検討**: 将来的に開発アプリで「審判用操作画面（タブレット）と観客用スコア画面（外部モニター）の分離表示」を実装する場合、テスト環境（開発者向けオプションの「2画面表示をシミュレート」）とDP Alt Mode対応実機での検証を行う。

---

## 8. 補足：AIアシスタントとのやり取り（背景ログ）

### 整理の背景・目的
- 個人開発しているAndroidアプリ（柔術スコアボード等）の検証や、イベント・会場での外部モニター出力を想定し、手持ち端末・購入候補端末ごとの外部ディスプレイ出力の可否と技術的仕様をまとめておきたかった。
- 特に「USB-Cポートがあるのに有線出力できないタブレット（Pixel TabletやGalaxy Tab FE等）がある理由」と、「DisplayLinkを使えば無理やり有線ミラーリングできるが、`Presentation` APIによる2画面分離出力まではできない」という技術的境界線を明確化するために本メモを作成した。
