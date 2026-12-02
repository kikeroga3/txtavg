# txtavg
<img width="240" height="240" alt="txtavg" src="https://github.com/user-attachments/assets/75a55c8e-43d5-4961-a115-3aca4866e534" />

[English](#english)

シナリオを作って、オンラインで公開・共有し、みんなで遊べるテキストアドベンチャーゲームエンジンです。

自分だけの冒険を作って、世界中のプレイヤーに楽しんでもらいましょう！

## 特徴

- シンプルな命令体系でテキストアドベンチャーを制作できます。
- Web上に公開されたシナリオをオンラインでプレイできます。
- 自作シナリオを共有して、みんなに遊んでもらえます。
- Windows版とAndroid版に対応しています。
- 日本語・英語のほか、半角・全角文字を使用できます。

<img width="326" height="503" alt="txtavg_httpinfo" src="https://github.com/user-attachments/assets/4eb16663-e352-4830-bf62-4c2cf4af02df" />

## ファイル一覧

| ファイル名             | 説明                                                       |
| ----------------- | -------------------------------------------------------- |
| `enc_txt2scn.exe` | シナリオのテキストファイルをプレイ用にコンパイル（暗号化）します。`open.txt` → `open.scn` |
| `enc_scn2hex.exe` | コンパイル済みシナリオをWeb公開用のテキスト形式に変換します。`open.scn` → `open.hex`  |
| `testavg.exe`     | Windows用オフラインプレイヤー。ローカルPCにある`.scn`ファイルのテストプレイに使用します。     |
| `txtavg.exe`      | Windows用オンラインプレイヤー。Web上に公開された`.hex`ファイルをプレイします。          |
| `txtavg.apk`      | Android用オンラインプレイヤー。Web上に公開された`.hex`ファイルをプレイします。          |

## シナリオの作り方

### 1. テキストファイルを作成する

任意のテキストエディタで、`open.txt` という名前のファイルを作成してください。

- 文字コード：**UTF-8**
- 日本語・英語どちらでもOK。
- 半角・全角文字のどちらも使用できます。

### 2. 命令一覧

覚える命令は、わずか **9個**！

#### `@END`

シナリオを終了します。

#### `@INP`

タッチまたはマウスクリック待ちになります。

直前に `@SEL` 命令を記述しておくと、プレイヤーから選択番号の入力を受け付けます。

#### `@RET`

ジャンプ先から、ジャンプ命令の直後の位置に戻ります。

`@JMP`、`@SEL`、`@IF` などによるジャンプと組み合わせて使用します。

#### `@SEL` ラベル名

プレイヤーが選択番号を入力したとき、対応するラベルへジャンプします。

※ラベル名は `＊` を付けずに指定します。

#### `@JMP` ラベル名

指定したラベルへ無条件にジャンプします。

※ラベル名は `＊` を付けずに指定します。

#### `@FLG` フラグ番号 値

指定したフラグに値をセットします。

- フラグ番号：`0～249`（全250個）
- フラグの値：`0～10`

**特殊指定**

| 指定値     | 動作                   |
| ------- | -------------------- |
| `11～20` | 1の位の数値分だけデクリメント（減算）  |
| `21～30` | 1の位の数値分だけインクリメント（加算） |
| `31～40` | 0～10の乱数をセット          |

※フラグの値は常に `0～10` の範囲内に収まります。

**使用例**

```
@FLG 13 1
```

フラグ13に `1` をセットします。

```
@FLG 13 37
```

フラグ13に `0～7` の乱数をセットします。

```
@FLG 13 15
```

フラグ13から `5` を減算します。

```
@FLG 13 21
```

フラグ13に `1` を加算します。

#### `@IF` フラグ番号 値 ラベル名

フラグの値を判定し、条件が成立した場合に指定したラベルへジャンプします。

※ラベル名は `＊` を付けずに指定します。

**特殊指定**

| 指定値     | 比較条件         |
| ------- | ------------ |
| `20～29` | フラグの値 ＞ 0～9  |
| `31～40` | フラグの値 ＜ 1～10 |

**使用例**

```
@IF 3 1 Signavio
```

フラグ3の値が `1` なら、ラベル `＊Signavio` へジャンプします。

```
@IF 6 23 Signavio
```

フラグ6の値が `3` より大きければ、ラベル `＊Signavio` へジャンプします。

```
@IF 9 37 Signavio
```

フラグ9の値が `7` より小さければ、ラベル `＊Signavio` へジャンプします。

#### `@RUN` ファイル名

別のシナリオファイルを読み込んで実行します。

**使用例**

```
@RUN act5.scn
```

`act5.scn` を読み込んで実行します。

#### `＊ラベル名`

ジャンプ先となるラベルを設置します。

`＊` の後に半角英数字で任意の名前を指定できます。

**使用例**

```
＊S4HANA
```

## シナリオのサンプル

古典的名作テキストアドベンチャー「ミステリーハウス」をイメージしたサンプルです。

```
◇◇◇ ミステリーハウス ◇◇◇
＊Start
--- 家の外 ---
目の前にヴィクトリア風の荒れ果てた屋敷がある。
あなたは今その前に立っている。
1:玄関に行く　2:考える　3:帰る
@SEL Lb00
@SEL Think
@SEL Owari
@INP

＊Think
あなたはある日突然、謎の人物から届いた招待状で、
この館に招かれた。怪しいとは思ったが興味をひかれて
ここまでやってきたのだ。
@INP
@JMP Start

＊Lb00
--- 玄関 ---
玄関の前にきた。
1:ドアを開ける　2:ノックする　3:はなれる
@SEL Lb01
@SEL Knock
@SEL Start
@INP

＊Knock
返事はない。
@JMP Lb00

＊Lb01
--- エントランス・ホール ---
ドアを開けて中に入ると、後ろで鍵の閉まる音がした。
戻ってノブをまわしてみたがドアはもう開かない。
気配を感じて振り返るとホールの中央に数人の男女が
立っている。
1:あたりをみる　2:話す
@SEL Lb03
@SEL Lb02
@INP
...
```

## シナリオのテストプレイ

シナリオが書けたら、さっそく動かしてみましょう！

1. `enc_txt2scn.exe` を実行し、`open.txt` をコンパイル（暗号化）して `open.scn` を作成します。
2. 作成した `.scn` ファイルを `testavg.exe` にドラッグ＆ドロップします。
3. シナリオが起動するので、実際にプレイして動作を確認してください。

**補足**

- `testavg.exe` にファイルを指定せず単独で実行すると、自動的に `open.scn` を読み込んでスタートします。
- ローカルPCにある任意の `.scn` ファイルをドラッグ＆ドロップしてテストプレイできます。

## シナリオの公開・共有

シナリオが完成したら、Webで公開してみんなに遊んでもらいましょう！

### 1. 公開用ファイルを作成する

`enc_scn2hex.exe` を使って、コンパイル済みの `.scn` ファイルをWeb公開用の `.hex` ファイルに変換します。

### 2. シナリオを送る

現在は、以下いずれかのメールアドレス宛に、`.scn` または `.hex` ファイルをZIP形式で圧縮して送ってください。

- [kikeroga@gmail.com](mailto:kikeroga@gmail.com)
- [tko_soft@yahoo.co.jp](mailto:tko_soft@yahoo.co.jp)

### 3. 公開されたシナリオを遊ぶ

投稿されたシナリオは、以下のWebサイトにタイトルごとのサブフォルダを作成して配置されます。

[**TXTAVG - THE NINJA**](http://txtavg.the-ninja.jp/)

登録可能なタイトル数は、`0000～9999` の **全10,000タイトル**！

面白いシナリオ、奇想天外なシナリオ、短編でも長編でも大歓迎。

どんどん作って、どんどん送ってください！

みんなでテキストアドベンチャーを楽しみましょう！

<a id="english"></a>
# English

**txtavg** is a text adventure game engine that lets you create, share, and play text adventure scenarios online.

Create your own scenarios, publish them on the web, and enjoy adventures created by others!

## Features

- Create text adventure scenarios using a simple command system.
- Play scenarios hosted on the web.
- Share your scenarios with other players.
- Available for Windows and Android.
- Supports both Japanese and English text.

<img width="326" height="503" alt="txtavg_httpinfo" src="https://github.com/user-attachments/assets/4eb16663-e352-4830-bf62-4c2cf4af02df" />

## Included Files

| File              | Description                                                                                        |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| `enc_txt2scn.exe` | Compiles (encrypts) a scenario text file for gameplay. Converts `open.txt` into `open.scn`.        |
| `enc_scn2hex.exe` | Encodes a compiled scenario into text format for web hosting. Converts `open.scn` into `open.hex`. |
| `testavg.exe`     | Offline Windows scenario player. Use it to test `.scn` files stored on your local PC.              |
| `txtavg.exe`      | Online Windows scenario player. Plays `.hex` scenarios hosted on the web.                          |
| `txtavg.apk`      | Online Android scenario player. Plays `.hex` scenarios hosted on the web.                          |

## Creating a Scenario

### 1. Create a Text File

Use any text editor to create a file named `open.txt`.

- Character encoding: **UTF-8**
- Japanese and English are both supported.
- Both full-width and half-width characters can be used.

### 2. Scenario Commands

There are only **9 commands** to learn!

#### `@END`

Ends the scenario.

#### `@INP`

Waits for a touch or mouse click.

If `@SEL` commands are placed before `@INP`, the player can select an option by entering its corresponding number.

#### `@RET`

Returns to the point immediately following the most recent `@JMP`, `@SEL`, or `@IF` jump.

Can also be used to return from a jump made after `@JMP`, `@INP`, or `@IF`.

#### `@SEL` LabelName

Jumps to the specified label when the corresponding selection number is entered.

**Note:** Specify the label name without the `＊` character.

#### `@JMP` LabelName

Unconditionally jumps to the specified label.

**Note:** Specify the label name without the `＊` character.

#### `@FLG` FlagNumber Value

Sets a value to a flag.

- Flag numbers: `0` to `249` (250 flags in total).
- Flag values: `0` to `10`.

**Special values:**

| Value     | Operation                       |
| --------- | ------------------------------- |
| `11`–`20` | Decrement by 1–10 (subtract)    |
| `21`–`30` | Increment by 1–10 (add)         |
| `31`–`40` | Set a random value from 0 to 10 |

Flag values are always limited to the range of `0` to `10`.

**Examples:**

```
@FLG 13 1
```

Sets flag 13 to `1`.

```
@FLG 13 37
```

Sets flag 13 to a random value from `0` to `7`.

```
@FLG 13 15
```

Subtracts `5` from flag 13.

```
@FLG 13 21
```

Adds `1` to flag 13.

#### `@IF` FlagNumber Value LabelName

Checks the value of a flag and jumps to the specified label if the condition is true.

**Note:** Specify the label name without the `＊` character.

**Special values:**

| Value     | Condition         |
| --------- | ----------------- |
| `20`–`29` | Flag value > 0–9  |
| `31`–`40` | Flag value < 1–10 |

**Examples:**

```
@IF 3 1 Signavio
```

If flag 3 is equal to `1`, jumps to `*Signavio`.

```
@IF 6 23 Signavio
```

If flag 6 is greater than `3`, jumps to `*Signavio`.

```
@IF 9 37 Signavio
```

If flag 9 is less than `7`, jumps to `*Signavio`.

#### `@RUN` FileName

Loads and executes another scenario file.

**Example:**

```
@RUN act5.scn
```

Loads and executes `act5.scn`.

#### `＊LabelName`

Defines a label that can be used as a jump destination.

A label name can be any combination of half-width alphanumeric characters placed after the `＊` character.

**Example:**

```
＊S4HANA
```

## Scenario Example

Here is a simple example inspired by the classic text adventure game **Mystery House**.

```
◇◇◇ MYSTERY HOUSE ◇◇◇
＊Start
--- Outside the House ---
Before you stands a dilapidated Victorian mansion.
You are standing right in front of it.
1: Go to the front door　2: Think　3: Go home
@SEL Lb00
@SEL Think
@SEL Owari
@INP

＊Think
One day, you suddenly received an invitation from a mysterious stranger,
inviting you to this mansion.
You thought it was suspicious, but curiosity got the better of you,
and you came all the way here.
@INP
@JMP Start

＊Lb00
--- Front Entrance ---
You have arrived at the front entrance.
1: Open the door　2: Knock　3: Step away
@SEL Lb01
@SEL Knock
@SEL Start
@INP

＊Knock
There is no answer.
@JMP Lb00

＊Lb01
--- Entrance Hall ---
As you open the door and step inside, you hear it lock behind you.
You turn back and try the doorknob, but the door will no longer open.
Sensing something, you turn around and see several men and women
standing in the middle of the hall.
1: Look around　2: Talk to them
@SEL Lb03
@SEL Lb02
@INP
...
```

## Testing Your Scenario

Once you have finished writing your scenario:

1. Run `enc_txt2scn.exe` to compile (encrypt) `open.txt` into `open.scn`.
2. Drag and drop the compiled `.scn` file onto `testavg.exe` to test your scenario.
3. Play through your scenario and make sure everything works as expected.

**Note:**

- If you run `testavg.exe` without specifying a file, it automatically loads `open.scn`.
- You can test any local `.scn` file by dragging it onto `testavg.exe`.

## Publishing Your Scenario

Once your scenario is complete, it's time to share it with everyone!

### 1. Prepare Your Files

Use `enc_scn2hex.exe` to convert your compiled `.scn` file into `.hex` format for web hosting.

### 2. Submit Your Scenario

For now, please send your `.scn` or `.hex` file in a ZIP archive to either of the following email addresses:

- [kikeroga@gmail.com](mailto:kikeroga@gmail.com)
- [tko_soft@yahoo.co.jp](mailto:tko_soft@yahoo.co.jp)

### 3. Play Online

Published scenarios will be organized into individual subfolders on the following website:

[**TXTAVG - THE NINJA**](http://txtavg.the-ninja.jp/)

There are **10,000 available title slots**, numbered from `0000` to `9999`.

We look forward to receiving your creations. Have fun making and sharing text adventures!
