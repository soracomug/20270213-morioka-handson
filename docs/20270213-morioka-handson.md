# Wio LTE JP Version × SORACOM 初心者ハンズオン（90分）

## はじめに

90分で「Wio LTEのLEDを光らせる → LTEでデータを送る → SORACOMの画面でグラフを見る」までを体験します。プログラミングやIoTが初めての方を対象にしています。

**Wio LTE JP Version とは**：Seeed社製のマイコンボードで、LTE通信モジュールを内蔵しています。Wi-Fiがない場所でも、SIMを挿せば携帯電話の電波でインターネットにデータを送れます。センサーはGrove端子に差し込むだけで、はんだ付けは不要です。

| 項目 | 内容 |
| --- | --- |
| マイコン | STM32F405RG（ARM Cortex-M4、168MHz） |
| 通信モジュール | Quectel EC21-J（LTE Cat.1） |
| SIMサイズ | nano SIM |
| 電源 | microUSB（PCのUSBまたは2A以上のUSB電源） |
| 開発環境 | Arduino IDE ＋ ライブラリ「Wio LTE for Arduino」 |

### この日のゴール

- [ ] Arduino IDEからWio LTEにプログラムを書き込める
- [ ] Wio LTEのLEDを好きな色で光らせられる
- [ ] SORACOM IoT SIMでLTE通信し、データをSORACOM Harvest Dataに送れる
- [ ] Harvest Dataの画面で送ったデータをグラフで確認できる

### タイムテーブル（90分）

| 時間 | 章 | やること |
| --- | --- | --- |
| 0:00–0:05 | はじめに・用語集 | 全体説明、機材確認 |
| 0:05–0:25 | 1章 開発環境の準備 | Arduino IDE、ボード定義、ライブラリ、ドライバー |
| 0:25–0:35 | 2章 Wio LTEの準備 | アンテナ・SIM取り付け、通常モード／DFUモード |
| 0:35–0:45 | 3章 LED点灯 | 初めての書き込み（Lチカ） |
| 0:45–1:00 | 4章 SIM登録とHarvest設定 | SORACOMユーザーコンソールでの設定 |
| 1:00–1:15 | 5章 データ送信 | 稼働時間をHarvest Dataへ送ってグラフ表示 |
| 1:15–1:25 | 6章 センサー（発展・選択式） | 7種類から1つ選んで値を送る |
| 1:25–1:30 | 7章 あとかたづけ | 課金を止める操作、質疑 |

1章は環境によって時間がかかります。**できれば当日までにインストールを済ませてください**（事前課題）。当日は確認だけにすると、後半に余裕ができます。

### 持ち物・機材

| もの | 備考 |
| --- | --- |
| PC（Windows 10/11 または macOS） | USB-A端子がない場合は変換アダプター |
| Wio LTE JP Version | LTEアンテナ2本が付属 |
| microUSBケーブル | **データ通信対応**のもの。充電専用は不可。抵抗が大きいケーブルだと再起動を繰り返すことがあります |
| SORACOM IoT SIM（plan-D、nano） | 会場で配布、または事前購入 |
| SORACOMアカウント | 事前作成を推奨。クレジットカード登録が必要 |
| Groveセンサー（任意） | 6章で1つ選んで使用（温湿度・ボタン・磁気スイッチ・超音波距離・3軸加速度・ブザー・GPS）。すべてGrove IoT スターターキット for SORACOMに同梱 |

SIMは **plan-D** を使います。Wio LTE向けのSORACOM公式コンテンツはplan-Dを前提にしています。他のプランはモジュールのファームウェアによっては使えません。

---

## 用語集

資料に出てくる専門用語をまとめました。わからない言葉が出てきたら、ここに戻って確認してください。

### ハードウェア（機材）

| 用語 | 読み方 | 意味 |
| --- | --- | --- |
| Seeed | シード | 中国・深圳の電子機器メーカー。Wio LTEやGroveセンサーを作っています。日本法人はSeeed K.K.です |
| Wio LTE JP Version | ワイオ エルティーイー | Seeed社のマイコンボード。LTE通信モジュールを内蔵し、SIMを挿すと携帯電話の電波でデータを送れます。JP Versionは日本の電波に対応した版です |
| マイコン | — | 小さなコンピューター（マイクロコンピューター）。書き込んだプログラムに従って、LEDやセンサーを動かします |
| 通信モジュール | — | 携帯電話の電波で通信するための部品。Wio LTEには「EC21-J」が載っています |
| LTE / LTE Cat.1 | エルティーイー / キャット ワン | スマートフォンと同じ携帯電話の通信方式。Cat.1はIoT向けの、速度を抑えて省電力にした規格です |
| アンテナ | — | 電波を送受信する部品。付属の2本を「LTE」と書かれたコネクターに付けます |
| SIM / nano SIM | シム / ナノシム | 携帯電話会社の回線を使うためのICカード。nanoはいちばん小さいサイズです |
| microUSB | マイクロ ユーエスビー | Wio LTEの給電とPCとの通信に使う端子。充電専用ケーブルではなく、データ通信対応のケーブルが必要です |
| LED / フルカラーLED | エルイーディー | 光る部品。フルカラーLEDは赤・緑・青の明るさを組み合わせて、いろいろな色を出せます |
| RSTボタン | リセット | 押すとWio LTEが再起動します |
| BOOTボタン | ブート | 押したまま起動すると、プログラム書き込み用のDFUモードになります |
| Grove | グローブ | Seeed社のセンサー接続規格。4本線のケーブルを差し込むだけで、はんだ付けなしでセンサーをつなげます |
| D38 / I2C / UART | ディーサンジュウハチ / アイスクエアシー / ユーアート | Wio LTEのGrove端子の名前。センサーの種類ごとに、つなぐ端子が決まっています |
| センサー | — | 温度・距離・傾きなど、周りの状態を数値として読み取る部品です |
| GPS | ジーピーエス | 人工衛星の電波から、今いる場所（緯度・経度）を求める仕組みです |

### 開発環境（パソコン側）

| 用語 | 読み方 | 意味 |
| --- | --- | --- |
| Arduino | アルドゥイーノ | マイコンを手軽にプログラムするための仕組み。初心者向けの電子工作で広く使われています |
| Arduino IDE | アルドゥイーノ アイディーイー | Arduinoのプログラムを書いてマイコンに書き込むためのアプリ。IDEは「統合開発環境」の略です |
| スケッチ | — | Arduinoでのプログラムの呼び方。1つのスケッチが1つのプログラムです |
| スケッチ例（サンプル） | — | ライブラリに付いている、すぐ動かせるお手本のスケッチです |
| ボード定義 / ボードマネージャ | — | ボード定義は、Arduino IDEに特定のマイコンの扱い方を教える追加ファイル。ボードマネージャはそれを入れる画面です |
| ライブラリ | — | よく使う処理をまとめた部品集。「Wio LTE for Arduino」を入れると、LEDやLTEを短い命令で使えます |
| コンパイル | — | 人が書いたスケッチを、マイコンが実行できる形に変換すること。書き込みボタンを押すと自動で行われます |
| 書き込み | — | 変換したプログラムをマイコンに送り込むこと。「アップロード」とも言います |
| ドライバー | — | パソコンがUSBにつないだ機器を正しく認識するためのソフト |
| Virtual COM Port | バーチャル コム ポート | 通常モードのWio LTEとパソコンがやり取りするためのドライバー（Windows用） |
| WinUSB / Zadig | ウィンユーエスビー / ザディグ | DFUモードで書き込むためのドライバーと、それを入れるツール（Windows用） |
| 通常モード | — | 書き込んだプログラムが動いている状態。RSTを押すとこのモードで起動します |
| DFUモード | ディーエフユー | プログラムを書き込むための待機状態。BOOTを押しながら起動すると入ります |
| シリアルモニタ | — | Wio LTEが出すメッセージ（ログ）をパソコンで表示する画面です |
| baud（ボーレート） | ボー | シリアル通信の速さ。Wio LTEとパソコンで同じ値（今回は115200）にそろえます |
| ログ | — | プログラムが動いた記録として表示されるメッセージです |
| Lチカ | エルチカ | LEDをチカチカ点滅させること。電子工作の最初の一歩として定番です |

### SORACOM（クラウド側）

| 用語 | 読み方 | 意味 |
| --- | --- | --- |
| SORACOM | ソラコム | IoT向けの通信とクラウドサービスを提供する会社。今回のSIMとデータ保存に使います |
| IoT | アイオーティー | 「モノのインターネット」。センサーや機械をネットにつなぎ、データを集めたり遠隔操作したりすることです |
| IoT SIM / SORACOM Air | ソラコム エア | SORACOMが提供するIoT機器向けのSIMと、その通信サービス |
| plan-D | プラン ディー | SORACOMの日本向けSIMの料金プランの1つ。Wio LTEの公式手順はこのプランが前提です |
| ユーザーコンソール | — | SORACOMの管理画面（Webサイト）。SIMの登録や設定をここで行います |
| カバレッジタイプ | — | SIMを使う地域の区分。今回は「日本」を選びます |
| IMSI | アイエムエスアイ | SIM1枚ごとに決まっている識別番号。SIMの登録に使います |
| パスコード | — | SIMの台紙に書かれた登録用のコード。IMSIと一緒に入力します |
| SIMグループ | — | 複数のSIMに同じ設定をまとめて適用するための入れ物です |
| SORACOM Harvest Data | ハーベスト データ | 送ったデータを保存し、グラフで表示してくれるSORACOMのサービス |
| クーポン | — | SORACOMの利用料金に充てられる割引コード。Wio LTEに1,000円分が付属します |

### 通信・データ

| 用語 | 読み方 | 意味 |
| --- | --- | --- |
| APN | エーピーエヌ | SIMで接続する先の名前。SORACOMでは `soracom.io` を指定します |
| JSON | ジェイソン | データを `{"名前":値}` の形で書く書式。例：`{"temp":23.0}` |
| UDP | ユーディーピー | データを送る方式の1つ。手順が少なく、IoT機器でよく使われます |
| uptime | アップタイム | Wio LTEが起動してからの経過時間（秒）。5章で送るデータです |
| 201 | — | SORACOMから返ってくる「データを受け取りました」という合図の番号です |
| 電波強度（RSSI） | アールエスエスアイ | 受信している電波の強さ。数値が大きい（0に近い）ほど強い電波です |

---

## 1章 開発環境の準備（20分）

Arduino IDE 2 にWio LTE用の「ボード定義」と「ライブラリ」を追加し、Windowsの場合はドライバーを2種類入れます。

**この章のゴール**：「ツール → ボード」で *Seeed Wio LTE Cat.1* を選べる状態になる。

### 1-1. Arduino IDE 2 をインストールする

1. [Arduino公式サイト](https://www.arduino.cc/en/software) からOSに合った Arduino IDE 2 をダウンロードしてインストールします。
2. 起動して英語表示の場合は、[File] → [Preferences] の Language で日本語にできます。

Wio LTEはブラウザ版の Arduino Cloud Editor には対応していません。必ずPCにインストールしてください。

### 1-2. ボード定義を追加する

「ボード定義」は、Arduino IDEに「このマイコン向けにプログラムを作る方法」を教えるファイルです。

1. [ファイル] → [基本設定] を開きます。
2. [追加のボードマネージャのURL] に次のURLを入力し、[OK] を押します。

   ```text
   http://www.seeed.co.jp/package_SeeedJP_index.json
   ```

3. [ツール] → [ボード] → [ボードマネージャ] を開き、検索欄に `seeed stm32` と入力します。
4. 「**SeeedJP STM32 Boards**」をインストールします。バージョン **1.7** での動作が確認されています。失敗する場合は別バージョンを試します。
5. [ツール] → [ボード] → [SeeedJP STM32 Boards] → **[Seeed Wio LTE Cat.1]** を選びます。

### 1-3. ライブラリを追加する

「ライブラリ」は、LEDを光らせる・LTEにつなぐといった処理を短い命令で使えるようにする部品集です。

1. [スケッチ] → [ライブラリをインクルード] → [ライブラリを管理] を開きます。
2. 検索欄に `wio lte` と入力し、「**Wio LTE for Arduino**」をインストールします。
3. [ファイル] → [スケッチ例] に「Wio LTE for Arduino」が出ていれば成功です。

### 1-4. ドライバーを入れる（Windowsのみ）

Wio LTEには「通常モード」と「書き込み用のDFUモード」があり、Windowsではそれぞれにドライバーが必要です。

| ドライバー | 使うモード | 入れ方 | 成功の目印（デバイスマネージャー） |
| --- | --- | --- | --- |
| Virtual COM Port | 通常モード（シリアルモニター） | [手順ページ](https://seeedjp.github.io/Wiki/Wio_LTE_for_Arduino/InstallVCOMDriver-ja.html) のドライバーを入手し、64bitなら `dpinst_amd64.exe` を実行 | ポート（COMとLPT）に「STMicroelectronics Virtual COM Port (COMx)」 |
| WinUSB（Zadigで入れる） | DFUモード（書き込み） | 下の手順 | ユニバーサル シリアル バス デバイスに「STM32 BOOTLOADER」 |

**ZadigでWinUSBを入れる手順**（2章のDFUモードを先に読んでから行うとスムーズです）

1. [Zadig](https://zadig.akeo.ie/) の Download → Other versions から **zadig-2.3.exe** を入手します。他のバージョンでは動かないことがあります。
2. Wio LTEをDFUモードでPCに接続します（BOOTボタンを押しながらUSBを挿す）。
3. zadig-2.3.exe を起動し、[Options] → [List All Devices] をクリックします。
4. 「STM32 BOOTLOADER」を選び、Driver欄の右側を「WinUSB」にして [Install Driver] を押します。

**macOSの場合**：ターミナルで Homebrew を入れ、次のコマンドを実行します。Xcode Command Line Tools も必要です。

```bash
brew install libusb dfu-util
```

**Linuxの場合**：追加のソフトはありません。

### うまくいかないとき

- **ボードマネージャに出てこない**：URLの打ち間違い（前後の空白を含む）を確認し、IDEを再起動します。
- **「ほかのデバイス > STM32 BOOTLOADER」と表示される**：WinUSBドライバーが入っていません。Zadigの手順をやり直します。
- **「ほかのデバイス > STM32 Virtual ComPort in FS Mode」と表示される**：Virtual COM Portドライバーを入れ直します。

---

## 2章 Wio LTEの準備と動作モード（10分）

アンテナとSIMを取り付け、「通常モード」と「DFUモード」の切り替えを覚えます。**この切り替えが、この日いちばんつまずきやすいポイントです。**

### 2-1. アンテナとSIMを取り付ける

作業は必ずUSBケーブルを抜いた状態で行います。

1. 付属のLTEアンテナ2本を、基板の「LTE」と書かれた小さなコネクター2つに差し込みます。真上から「カチッ」というまでまっすぐ押します。斜めに押すとコネクターが壊れます。
2. nanoサイズのIoT SIMを、裏面のSIMスロットに差し込みます。向きはスロット横の印刷を確認します。迷ったらスタッフに声をかけてください。
3. SIMの台紙に書かれた **IMSI** と **パスコード** は4章で使うので、捨てずに手元に置いておきます。

SIMを挿したままでも、3章のLED点灯は問題なく動きます。

### 2-2. ボタンは2つだけ覚える

| ボタン | 役割 |
| --- | --- |
| **RST**（リセット） | 押すと再起動します |
| **BOOT** | これを押したまま起動すると、書き込み用のDFUモードになります |

### 2-3. 通常モードとDFUモード

| モード | いつ使う | 入り方 | Windowsのデバイスマネージャー表示 |
| --- | --- | --- | --- |
| 通常モード | 書き込んだプログラムを動かすとき、シリアルモニターを見るとき | ボタンを押さずUSBを挿す。挿したままなら **RSTを押す** | ポート > STMicroelectronics Virtual COM Port |
| DFUモード | プログラムを書き込むとき | **BOOTを押しながら**USBを挿す。挿したままなら **BOOTを押したままRSTを押して離し、最後にBOOTを離す** | ユニバーサル シリアル バス デバイス > STM32 BOOTLOADER |

覚え方は「**書く前にBOOT+RST、書いたらRST**」です。このあとの書き込みは、毎回この流れを繰り返します。

1. BOOT+RSTでDFUモードにする
2. Arduino IDEで書き込む（→ ボタン）
3. RSTを押して通常モードで動かす

### 2-4. 電源の注意

- LTE通信中は瞬間的に最大2Aを使います。USBハブ経由だと電力が足りず、再起動を繰り返すことがあります。**PC本体のUSB端子に直接**挿してください。
- ACアダプターで動かす場合は、2A以上を供給できるものを使います。

---

## 3章 LED点灯（10分）

基板上のフルカラーLEDを光らせて、「書き込んで動かす」流れを一度通します。まずサンプルをそのまま動かし、次に自分で色を変えます。

### 3-1. サンプルを書き込む

1. [ファイル] → [スケッチ例] → [Wio LTE for Arduino] → [basic] → **[LedSetRGB]** を開きます。
2. [ツール] → [ボード] が **Seeed Wio LTE Cat.1** になっていることを確認します。
3. Wio LTEを **DFUモード** にします（BOOTを押したままRST）。
4. 画面左上の **→（書き込み）** ボタンを押します。初回はコンパイルに1〜2分かかります。
5. 下の出力欄に `DFU end` と出たら書き込み完了です。
6. **RST** を押して通常モードに戻します。LEDが虹色に変化したら成功です。

書き込みでエラーになるときは、ほとんどがDFUモードになっていないか、WinUSBドライバーが入っていないのが原因です（1章 1-4）。

### 3-2. 自分で色を決める（信号機）

[ファイル] → [新規スケッチ] を開き、中身をすべて消して次のコードを貼り付けます。3-1と同じ手順で書き込むと、緑→黄→赤の順に光ります。

```cpp
#include <WioLTEforArduino.h>

WioCellular Wio;   // Wio LTEを操作するための部品

// 電源を入れたときに1回だけ動く
void setup() {
  Wio.Init();      // Wio LTEの初期化
}

// setup()のあと、ずっと繰り返し動く
void loop() {
  Wio.LedSetRGB(0, 10, 0);   // 緑（赤, 緑, 青）
  delay(2000);               // 2000ミリ秒 = 2秒待つ
  Wio.LedSetRGB(10, 6, 0);   // 黄
  delay(1000);
  Wio.LedSetRGB(10, 0, 0);   // 赤
  delay(2000);
}
```

**コードの読み方**

- `setup()` は最初に1回、`loop()` はそのあと無限に繰り返されます。Arduinoのプログラムはすべてこの形です。
- `Wio.LedSetRGB(赤, 緑, 青)` は0〜255で明るさを指定します。とてもまぶしいので、今回は10前後にしています。
- `delay(ミリ秒)` は指定した時間だけ待ちます。

**やってみよう**：数字を変えて好きな色やテンポにしてみましょう。紫は `(10, 0, 10)`、白は `(10, 10, 10)` です。

---

## 4章 SIM登録とSORACOM Harvest Dataの設定（15分）

SORACOMの管理画面（ユーザーコンソール）でSIMを登録し、届いたデータを保存する「Harvest Data」をONにします。この章はWio LTEを触りません。

**SORACOM Harvest Data とは**：デバイスから送ったデータをそのまま保存し、グラフで見せてくれるサービスです。サーバーを自分で用意する必要がありません。

### 4-1. アカウントを準備する

- [SORACOMユーザーコンソール](https://console.soracom.io/) にログインします。アカウントがない場合は [アカウント作成手順](https://users.soracom.io/ja-jp/guides/getting-started/create-account/) で作ります（クレジットカード登録が必要）。
- 画面右上のカバレッジタイプが **日本（Japan）** になっていることを確認します。
- 会場でクーポンが案内された場合は、この時点で登録します。Wio LTEに付属する1,000円分クーポンも使えます。

### 4-2. SIMを登録する

1. 左メニューの **[SIM管理]** を開き、**[+ SIM登録]** をクリックします。
2. SIM台紙の **IMSI** と **パスコード** を入力します。名前欄には `wiolte-handson` など分かりやすい名前を付けます。
3. **[登録]** をクリックします。SIM管理画面に表示され、状態が「準備完了」または「使用中」ならOKです。

詳しい手順：[IoT SIMをユーザーコンソールに登録する](https://users.soracom.io/ja-jp/guides/getting-started/register-sim/)

### 4-3. SIMグループを作ってSIMを入れる

Harvest Dataの設定は「SIMグループ」単位で行います。グループは、複数のSIMに同じ設定をまとめて適用する入れ物です。

1. 左メニューの **[SIMグループ]** → **[+ 追加]** で、名前 `wiolte-handson` のグループを作ります。
2. **[SIM管理]** に戻り、登録したSIMにチェックを入れます。
3. **[操作]** → **[所属グループを変更]** で、作ったグループを選んで **[グループ変更]** を押します。
4. SIMの「グループ」列にグループ名が出ていればOKです。

### 4-4. Harvest DataをONにする

1. **[SIMグループ]** で `wiolte-handson` を開き、**[基本設定]** タブを選びます。
2. **[SORACOM Harvest Data 設定]** を開き、スイッチを **ON** にします。他の項目は初期値のままで構いません。
3. **[保存]** を押し、確認画面で **[有効にする]** を押します。

これで、このグループのSIMから送ったデータがHarvest Dataに保存されるようになりました。

### うまくいかないとき

- **SIMが一覧に出ない**：カバレッジタイプが「日本」か確認します。
- **登録でエラーになる**：IMSIとパスコードの数字の読み間違い、余分な空白を確認します。別のアカウントで登録済みのSIMは登録できません。
- **料金が気になる**：目安と7章の止め方を先に読んでおくと安心です。

---

## 5章 LTEでデータを送る（15分）

Wio LTEがLTEにつながり、起動してからの秒数（uptime）をHarvest Dataへ送ります。公式サンプル「soracom-harvest」を使うので、コードを書く必要はありません。

データは次の順に流れます。

1. Wio LTEが `{"uptime":123}` のようなデータ（JSON）を作る
2. LTE回線（SORACOM Air）でSORACOMに送る
3. SORACOMがSIMのグループ設定を見て、Harvest Dataに保存する
4. ユーザーコンソールでグラフとして見る

### 5-1. サンプルを開いて送信間隔を変える

1. [ファイル] → [スケッチ例] → [Wio LTE for Arduino] → [soracom] → **[soracom-harvest]** を開きます。
2. 冒頭の `INTERVAL` を 60000（60秒）から **10000（10秒）** に変えます。ハンズオン中にグラフが早く伸びます。

```cpp
#define INTERVAL        (10000)   // 送信間隔（ミリ秒）
```

### 5-2. 書き込んで動かす

1. DFUモードにして（BOOT+RST）、**→（書き込み）** を押します。`DFU end` が出たら完了です。
2. **RST** を押して通常モードにします。
3. [ツール] → [ポート] でWio LTEのポート（Windowsは COMx）を選びます。
4. [ツール] → [シリアルモニタ] を開き、通信速度を **115200 baud** にします。
5. ログを最初から見たい場合は、モニタを開いたままもう一度RSTを押します。

LTEにつながるまで数十秒かかります。成功すると、次のようなログが繰り返し出ます。

```text
--- START ---------------------------------------------------
### I/O Initialize.
### Power supply ON.
### Turn on or reset.
### Connecting to "soracom.io".
### Setup completed.
### Open.
### Send.
Send:{"uptime":42}
### Receive.
Receive:201
### Close.
```

`Receive:201` が「SORACOMが受け取った」という合図です。

### 5-3. Harvest Dataでグラフを見る

1. ユーザーコンソールの **[SIM管理]** で、使っているSIMにチェックを入れます。
2. **[操作]** → **[データを確認]**（または「Harvest Data を表示」）を開きます。
3. `uptime` のグラフが10秒ごとに右肩上がりで伸びていれば成功です。自動更新をONにすると画面が動き続けます。

### 5-4. コードのポイント

| コード | やっていること |
| --- | --- |
| `Wio.PowerSupplyCellular(true)` | LTEモジュールの電源を入れる |
| `Wio.TurnOnOrReset()` | LTEモジュールを起動する |
| `Wio.Activate("soracom.io", "sora", "sora")` | SORACOMのAPNでLTEに接続する |
| `sprintf(data, "{\"uptime\":%lu}", millis() / 1000)` | 起動からの秒数をJSONにする |
| `Wio.SocketOpen("harvest.soracom.io", 8514, WIOLTE_UDP)` | Harvestの受付口に接続する |
| `Wio.SocketSend(connectId, data)` | データを送る |
| `Wio.SocketReceive(...)` | 返事（201）を受け取る |

デバイス側にはパスワードや認証キーがありません。SORACOMがSIMでデバイスを識別するので、安全にデータを送れます。

### うまくいかないとき

- **シリアルモニタに何も出ない**：通常モードか（RSTを押したか）、ポートと115200 baudを確認します。Windowsで不安定なら [Tera Term](https://teratermproject.github.io/) も使えます。
- **`Turn on or reset.` のあと ERROR**：USBをPC本体に直挿しし、ケーブルを交換します（電力不足）。
- **`Connecting to "soracom.io"` のあと ERROR**：SIMの向き、アンテナの接続、SIMの登録（4章）を確認し、窓際に移動します。
- **201は返るがグラフが出ない**：SIMがHarvest DataをONにしたグループに入っているか、表示期間が「直近1時間」などになっているか確認します。

---

## 6章 発展：センサーを選んでデータを送る（10分）

手元のGroveセンサーから1つ選び、その値をHarvest Dataへ送ります。どれを選んでも、5章と同じくグラフで確認できます。時間がない方は飛ばして構いません。

### 6-1. センサーを選ぶ

迷ったら ★ の少ないものから選んでください。早く終わったら2つ目に挑戦しても構いません。

| 選択肢 | センサー | つなぐ端子 | 難易度 | 送るデータ | こんな使い方 |
| --- | --- | --- | --- | --- | --- |
| A | 温湿度センサー | D38 | ★ | 気温・湿度 | 部屋やビニールハウスの環境監視 |
| B | ボタン | D38 | ★ | 押している（1）／いない（0） | 呼び出しボタン、出退勤の打刻 |
| C | 磁気スイッチ | D38 | ★ | 磁石が近い（1）／遠い（0） | ドアや窓の開け閉め検知 |
| D | 超音波距離センサー | D38 | ★★ | 距離（cm） | ゴミ箱の満杯検知、駐車場の在車検知 |
| E | 3軸加速度センサー | I2C | ★★★ | x・y・zの加速度（g） | 傾き・振動・転倒の検知 |
| F | ブザー | D38 | ★ | 送信のたびに「ピッ」と鳴らす（値はuptime） | 異常時の警報、通知音 |
| G | GPS | UART | ★★★ | 緯度・経度・衛星数 | 車両や荷物の位置追跡（屋外向け） |

センサーは、Groveケーブルで表の「つなぐ端子」につなぎます。つなぎ替えるときは、必ずUSBケーブルを抜いて電源を切ってください。コネクターは向きが合うときだけ入ります。

### 6-2. 選択肢A：温湿度センサー（いちばん簡単）

5章のスケッチ（soracom-harvest）を1行変えるだけです。共通テンプレート（6-3）は使いません。

1. USBを抜き、温湿度センサーを **D38** につなぎます。
2. 5章のスケッチ冒頭で、次の行の先頭にある `//` を消します。`//` は「この行は無視する」という意味で、消すとその行が有効になります。

   ```cpp
   // 変更前
   // #define SENSOR_PIN    (WIOLTE_D38)

   // 変更後
   #define SENSOR_PIN    (WIOLTE_D38)
   ```

3. DFUモードで書き込み、RSTで動かします。
4. シリアルモニタに `Current humidity = 45.00%  temperature = 23.00C` のような行が出れば成功です。
5. Harvest Dataに `temp` と `humi` のグラフが追加されます。センサーに息を吹きかけると湿度が上がります。

`ERROR!` が出る場合は、センサーがD38に挿さっているか確認します。

### 6-3. 選択肢B〜G：共通テンプレートを使う

B〜Gは、次の「共通テンプレート」に選んだセンサーのコードを差し込んで使います。

1. [ファイル] → [新規スケッチ] を開き、中身をすべて消してテンプレートを貼り付けます。
2. [ファイル] → [名前を付けて保存] で `sensor-harvest` などの名前で保存します。
3. 選んだ選択肢（6-4〜6-9）のコードを、テンプレートの **①〜④** の場所に貼ります。③は、もともとある `sprintf(...)` の1行を置き換えます。
4. DFUモードで書き込み、RSTで動かし、シリアルモニタ（115200 baud）で `Send:` と `Receive:201` を確認します。

**共通テンプレート**（10秒ごとに送信。差し替えないまま動かすと、5章と同じくuptimeを送ります）

```cpp
#include <WioLTEforArduino.h>
#include <stdio.h>

#define INTERVAL        (10000)   // 送信間隔（ミリ秒）
#define RECEIVE_TIMEOUT (10000)

// ===== ① センサーの設定（ここに貼る） =====

// ==========================================

WioCellular Wio;

void setup() {
  delay(200);
  SerialUSB.begin(115200);
  SerialUSB.println("");
  SerialUSB.println("--- START ---");

  Wio.Init();
  Wio.PowerSupplyCellular(true);  // LTEモジュールの電源ON
  Wio.PowerSupplyGrove(true);     // Grove端子の電源ON
  delay(500);

  SerialUSB.println("### Turn on or reset.");
  if (!Wio.TurnOnOrReset()) {
    SerialUSB.println("### ERROR! ###");
    return;
  }

  SerialUSB.println("### Connecting to \"soracom.io\".");
  if (!Wio.Activate("soracom.io", "sora", "sora")) {
    SerialUSB.println("### ERROR! ###");
    return;
  }

  // ===== ② センサーの準備（ここに貼る） =====

  // ==========================================

  SerialUSB.println("### Setup completed.");
}

void loop() {
  char data[100];

  // ===== ③ 送るデータを作る（この1行を置き換える） =====
  sprintf(data, "{\"uptime\":%lu}", millis() / 1000);
  // =====================================================

  SerialUSB.print("Send:");
  SerialUSB.println(data);

  int connectId = Wio.SocketOpen("harvest.soracom.io", 8514, WIOLTE_UDP);
  if (connectId < 0) {
    SerialUSB.println("### OPEN ERROR ###");
    delay(INTERVAL);
    return;
  }

  if (Wio.SocketSend(connectId, data)) {
    int length = Wio.SocketReceive(connectId, data, sizeof(data), RECEIVE_TIMEOUT);
    if (length > 0) {
      SerialUSB.print("Receive:");
      SerialUSB.println(data);
    } else {
      SerialUSB.println("### RECEIVE ERROR ###");
    }
  } else {
    SerialUSB.println("### SEND ERROR ###");
  }

  Wio.SocketClose(connectId);
  delay(INTERVAL);
}

// ===== ④ センサー用の関数（必要な選択肢だけ貼る） =====

// ======================================================
```

### 6-4. 選択肢B：ボタン

**つなぐ端子**：D38

```cpp
// ① センサーの設定
#define BUTTON_PIN  (WIOLTE_D38)
```

```cpp
// ② センサーの準備
pinMode(BUTTON_PIN, INPUT);
```

```cpp
// ③ 送るデータを作る
int pressed = digitalRead(BUTTON_PIN);           // 押していれば1、離していれば0
Wio.LedSetRGB(pressed ? 10 : 0, 0, 0);           // 押していたらLEDを赤にする
sprintf(data, "{\"button\":%d}", pressed);
```

**確認**：送信の瞬間（10秒ごと）にボタンを押したままにすると `{"button":1}` が送られ、LEDが赤くなります。Harvest Dataの `button` のグラフが0と1を行き来します。

### 6-5. 選択肢C：磁気スイッチ

**つなぐ端子**：D38

```cpp
// ① センサーの設定
#define MAGNETIC_SWITCH_PIN (WIOLTE_D38)
```

```cpp
// ② センサーの準備
pinMode(MAGNETIC_SWITCH_PIN, INPUT);
```

```cpp
// ③ 送るデータを作る
int closed = digitalRead(MAGNETIC_SWITCH_PIN);   // 磁石が近ければ1
sprintf(data, "{\"door\":%d}", closed);
```

**確認**：磁石をセンサーに近づけると `{"door":1}`、離すと `{"door":0}` になります。センサーをドア枠、磁石をドアに付ければ開閉センサーになります。

### 6-6. 選択肢D：超音波距離センサー

**つなぐ端子**：D38

**追加の準備**：専用ライブラリが必要です。[スケッチ] → [ライブラリをインクルード] → [ライブラリを管理] で `Grove Ultrasonic Ranger` を検索し、インストールします。

```cpp
// ① センサーの設定
#include <Ultrasonic.h>
#define ULTRASONIC_PIN  (WIOLTE_D38)
Ultrasonic UltrasonicRanger(ULTRASONIC_PIN);
```

②は貼るものがありません（空のままでOK）。

```cpp
// ③ 送るデータを作る
long distance = UltrasonicRanger.MeasureInCentimeters();   // 距離（cm）
sprintf(data, "{\"distance\":%ld}", distance);
```

**確認**：センサーの前に手や本をかざして近づけたり離したりすると、`distance` の値が変わります。

### 6-7. 選択肢E：3軸加速度センサー

**つなぐ端子**：I2C

```cpp
// ① センサーの設定
#define I2C_ADDRESS   (0x53)
#define REG_POWER_CTL (0x2d)
#define REG_DATAX0    (0x32)
```

```cpp
// ② センサーの準備
AccelInitialize();
```

```cpp
// ③ 送るデータを作る
float x, y, z;
AccelReadXYZ(&x, &y, &z);
sprintf(data, "{\"x\":%.2f,\"y\":%.2f,\"z\":%.2f}", x, y, z);
```

```cpp
// ④ センサー用の関数
void AccelInitialize() {
  Wire.begin();
  Wire.beginTransmission(I2C_ADDRESS);
  Wire.write(REG_POWER_CTL);
  Wire.write(0x08);
  Wire.endTransmission();
}

void AccelReadXYZ(float* x, float* y, float* z) {
  Wire.beginTransmission(I2C_ADDRESS);
  Wire.write(REG_DATAX0);
  Wire.endTransmission();

  if (Wire.requestFrom(I2C_ADDRESS, 6) != 6) {
    *x = 0;
    *y = 0;
    *z = 0;
    return;
  }

  int16_t val;
  ((uint8_t*)&val)[0] = Wire.read();
  ((uint8_t*)&val)[1] = Wire.read();
  *x = val * 2.0 / 512;
  ((uint8_t*)&val)[0] = Wire.read();
  ((uint8_t*)&val)[1] = Wire.read();
  *y = val * 2.0 / 512;
  ((uint8_t*)&val)[0] = Wire.read();
  ((uint8_t*)&val)[1] = Wire.read();
  *z = val * 2.0 / 512;
}
```

**確認**：机に平らに置くと、z が約1.0（重力の向き）になります。傾けると x・y・z の配分が変わります。

### 6-8. 選択肢F：ブザー

**つなぐ端子**：D38

ブザーは値を「読む」センサーではなく、音を「出す」装置です。この選択肢では、データを送るたびに「ピッ」と鳴らして送信の合図にします。送るデータは5章と同じuptimeです。

```cpp
// ① センサーの設定
#define BUZZER_PIN  (WIOLTE_D38)
```

```cpp
// ② センサーの準備
pinMode(BUZZER_PIN, OUTPUT);
digitalWrite(BUZZER_PIN, LOW);
```

```cpp
// ③ 送るデータを作る
digitalWrite(BUZZER_PIN, HIGH);                  // 鳴らす
delay(100);                                      // 0.1秒だけ
digitalWrite(BUZZER_PIN, LOW);                   // 止める
sprintf(data, "{\"uptime\":%lu}", millis() / 1000);
```

**確認**：10秒ごとに「ピッ」と鳴り、シリアルモニタに `Receive:201` が出ます。会場では音が重なるので、`delay(100)` より長くしないでください。

**発展**：加速度センサー（I2C）と同時につなげば、「傾いたら鳴らす」警報器が作れます。ボタンなどD38を使うセンサーとは、端子が同じなので同時には使えません。

### 6-9. 選択肢G：GPS

**つなぐ端子**：UART

**注意**：GPSは空が見える場所でないと位置が取れません。屋内では窓際に置いても、位置が決まる（測位する）まで数分以上かかるか、取れないことがあります。取れないあいだは `{"fix":0}` を送ります。

```cpp
// ① センサーの設定
#define GPS_TIMEOUT  (3000)                       // GPSの行を待つ最大時間（ミリ秒）
```

```cpp
// ② センサーの準備
GpsBegin(&Serial);                               // UART端子を9600bpsで開く
```

```cpp
// ③ 送るデータを作る
double lat, lon;
int sats;
if (GpsReadLocation(&lat, &lon, &sats, GPS_TIMEOUT)) {
  sprintf(data, "{\"lat\":%.6f,\"lon\":%.6f,\"sats\":%d}", lat, lon, sats);
} else {
  sprintf(data, "{\"fix\":0}");                   // まだ位置が取れていない
}
```

```cpp
// ④ センサー用の関数
HardwareSerial* GpsSerial;
char GpsData[100];
int GpsDataLength;

void GpsBegin(HardwareSerial* serial) {
  GpsSerial = serial;
  GpsSerial->begin(9600);
  GpsDataLength = 0;
}

// GPSから1行読む（行がそろっていなければNULL）
const char* GpsRead() {
  while (GpsSerial->available()) {
    char c = GpsSerial->read();
    if (c == '\r') continue;
    if (c == '\n') {
      GpsData[GpsDataLength] = '\0';
      GpsDataLength = 0;
      return GpsData;
    }
    if (GpsDataLength >= (int)sizeof(GpsData) - 1) {  // 長すぎる行は捨てる
      GpsDataLength = 0;
      continue;
    }
    GpsData[GpsDataLength++] = c;
  }
  return NULL;
}

// GGA行（位置情報）を読み取り、緯度・経度・衛星数を返す
bool GpsReadLocation(double* lat, double* lon, int* sats, unsigned long timeout) {
  while (GpsSerial->available()) GpsSerial->read();   // 古いデータを捨てる
  GpsDataLength = 0;

  unsigned long start = millis();
  while (millis() - start < timeout) {
    const char* line = GpsRead();
    if (line == NULL) continue;
    if (line[0] != '$' || strncmp(line + 3, "GGA,", 4) != 0) continue;

    // カンマ区切りの項目に分ける
    char field[10][16];
    int f = 0;
    int n = 0;
    for (const char* p = line; *p != '\0' && f < 10; p++) {
      if (*p == ',' || *p == '*') {
        field[f][n] = '\0';
        f++;
        n = 0;
      } else if (n < 15) {
        field[f][n++] = *p;
      }
    }
    if (f < 8) return false;
    if (atoi(field[6]) == 0) return false;            // 0 = 測位できていない

    double rawLat = atof(field[2]);                   // ddmm.mmmm
    double rawLon = atof(field[4]);                   // dddmm.mmmm
    int latDeg = (int)(rawLat / 100);
    int lonDeg = (int)(rawLon / 100);
    *lat = latDeg + (rawLat - latDeg * 100) / 60.0;
    *lon = lonDeg + (rawLon - lonDeg * 100) / 60.0;
    if (field[3][0] == 'S') *lat = -*lat;
    if (field[5][0] == 'W') *lon = -*lon;
    *sats = atoi(field[7]);
    return true;
  }
  return false;
}
```

**確認**：測位できると `{"lat":39.701234,"lon":141.151234,"sats":7}` のようなデータが送られます。`lat` が緯度、`lon` が経度、`sats` が捕まえている衛星の数です。地図アプリに緯度・経度を入れると、今いる場所が表示されます。

### うまくいかないとき（B〜G共通）

- **コンパイルエラーになる**：貼る場所（①〜④）を間違えていないか確認します。②と③は `{ }` の内側、①と④は外側です。③は元の `sprintf` 行を消してから貼ります。
- **`Ultrasonic.h: No such file` と出る（選択肢D）**：Grove Ultrasonic Ranger ライブラリが入っていません。
- **値が0のまま変わらない**：つなぐ端子を確認します。加速度センサーはI2C、GPSはUARTで、それ以外はD38です。
- **GPSで `{"fix":0}` が続く（選択肢G）**：空が見える場所へ移動し、数分待ちます。屋内では測位できないことがあります。
- **ブザーが鳴らない（選択肢F）**：D38につながっているか確認します。
- **`Receive:201` は出るがグラフが出ない**：Harvest Dataの画面を再読み込みします。送るデータの名前（`button` など）ごとに新しいグラフができます。

### さらに早く終わった人向け

- 別の選択肢にも挑戦してみましょう。
- 3章のLEDと組み合わせて、「距離が10cm未満ならLEDを赤にする」などの動きを足してみましょう。
- [basic] → [GetRSSI] で、電波の強さを表示できます。

---

## 7章 あとかたづけと注意事項（5分）

Harvest Dataは、ONにしたグループにSIMが入っている限り、送信していなくても毎日料金がかかります。続けて使わない方は、帰る前に次の操作をしてください。

### 7-1. 料金の目安

| サービス | 料金の目安（税込） |
| --- | --- |
| SORACOM Air（plan-D D-500MB） | 基本料金 385円/月（500MB込み） |
| SORACOM Harvest Data | 1 SIMあたり 5.5円/日（2,000リクエスト/日まで込み） |

金額は参考リポジトリ記載の目安です。最新は [日本カバレッジ IoT SIM 料金](https://soracom.jp/services/air/japan_coverage/) と [SORACOM Harvest 料金](https://soracom.jp/services/harvest/) で確認してください。Harvest Dataには無料利用枠があります。

### 7-2. 課金を止める

- [ ] Wio LTEのUSBケーブルを抜く（送信を止める）
- [ ] [SIM管理] → SIMを選択 → [操作] → [所属グループを変更] → 「グループ解除」（Harvest Dataの日額料金が止まります）
- [ ] または、グループ設定で Harvest Data を OFF にする

SIM自体の基本料金は、グループを外してもかかります。今後使わない場合は [IoT SIMの解約](https://users.soracom.io/ja-jp/docs/air/terminate-sim/) を検討してください。解約したSIMは再利用できず、日本カバレッジのSIMは返却が必要です。家で続ける予定なら解約は不要です。

### 7-3. Wio LTEを扱うときの注意

- アンテナのコネクターは壊れやすいので、抜くときは真上に引きます。付けたまま保管しても構いません。
- 基板は露出しています。金属の上に置いたり、濡れた手で触ったりしないでください。
- 保証は初期不良のみです。

### 参考リンク

- [Wio LTE JP Version 製品ページ（SORACOM IoTストア）](https://soracom.jp/store/5301/)
- [Wio LTE セットアップガイド（SORACOM Users）](https://users.soracom.io/ja-jp/guides/dev-boards/wio-lte/)
- [Wio LTE の開発環境を準備する](https://users.soracom.io/ja-jp/guides/dev-boards/wio-lte/development-environment/)
- [Wio LTE の稼働時間を SORACOM Harvest Data へ送信する](https://users.soracom.io/ja-jp/guides/dev-boards/wio-lte/harvest/)
- [Wio LTE for Arduino（Seeed K.K. Wiki）](https://seeedjp.github.io/Wiki/Wio_LTE_for_Arduino/Home-ja.html)・[セットアップ手順](https://seeedjp.github.io/Wiki/Wio_LTE_for_Arduino/Setup-ja.html)
- [WioLTEforArduino ライブラリ（GitHub）](https://github.com/SeeedJP/WioLTEforArduino)
- [参考：Wio BG770A ハンズオン（SORACOM UG）](https://github.com/soracomug/hands-on-wiobg770a)
