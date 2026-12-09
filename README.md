# Wio LTE JP Version × SORACOM 初心者ハンズオン（盛岡・2027年2月13日）

SORACOM UG のハンズオン「Wio LTE JP Version × SORACOM 初心者ハンズオン（90分）」の資料リポジトリです。

Wio LTE JP Version と SORACOM IoT SIM を使い、「LEDを光らせる → LTEでデータを送る → SORACOM Harvest Data でグラフを見る」までを90分で体験します。プログラミングやIoTが初めての方が対象です。

## 資料

- [ハンズオン資料](docs/20270213-morioka-handson.md)

## 内容

| 章 | 内容 |
| --- | --- |
| はじめに・用語集 | 全体説明、機材確認、用語の解説 |
| 1章 開発環境の準備 | Arduino IDE、ボード定義、ライブラリ、ドライバー |
| 2章 Wio LTEの準備 | アンテナ・SIMの取り付け、通常モード／DFUモード |
| 3章 LED点灯 | 初めての書き込み（Lチカ） |
| 4章 SIM登録とHarvest設定 | SORACOMユーザーコンソールでの設定 |
| 5章 データ送信 | 稼働時間をHarvest Dataへ送ってグラフ表示 |
| 6章 センサー（発展・選択式） | 7種類のGroveセンサーから1つ選んで値を送る |
| 7章 あとかたづけ | 課金を止める操作、取り扱いの注意 |

## 事前準備のお願い

1章の開発環境の準備は時間がかかることがあります。できれば当日までに、資料の1章に沿って Arduino IDE・ボード定義・ライブラリ（Windowsはドライバーも）のインストールを済ませてください。SORACOMアカウントの事前作成もおすすめします。

## 持ち物

- PC（Windows 10/11 または macOS）
- データ通信対応の microUSB ケーブル（充電専用は不可）
- Wio LTE JP Version、SORACOM IoT SIM（plan-D、nano）など、その他の機材は資料の「持ち物・機材」を参照してください

## 参考リンク

- [Wio LTE セットアップガイド（SORACOM Users）](https://users.soracom.io/ja-jp/guides/dev-boards/wio-lte/)
- [Wio LTE for Arduino（Seeed K.K. Wiki）](https://seeedjp.github.io/Wiki/Wio_LTE_for_Arduino/Home-ja.html)
- [参考：Wio BG770A ハンズオン（SORACOM UG）](https://github.com/soracomug/hands-on-wiobg770a)
