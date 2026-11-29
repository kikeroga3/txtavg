# txtavg
A text adventure game where you can share scenarios online and play them.
<pre>
各ファイルの説明
enc_txt2scn.exe        シナリオファイルをプレイ用にコンパイルする
enc_scn2hex.exe        コンパイルしたファイルをWebアップ用にテキストエンコード化する
testavg.exe            Windows用シナリオプレイヤー：ローカルPCにあるシナリオをテストプレイ
txtavg.exe             Windows用シナリオプレイヤー：Webホストにあるシナリオをプレイ
txtavg.apk             Android用シナリオプレイヤー：Webホストにあるシナリオをプレイ

シナリオの書き方
任意のテキストエディタで文字コードはUTF-8でopen.txtというファイル名で始めてください。
日本語でも英語でも半角でも全角でも大丈夫です。

命令一覧
@END
シナリオ終了

@INP
クリックまたはタッチ待ち

@RET
ジャンプ元の直後に戻る

@SEL Label
選択肢に応じて指定のラベルにジャンプします。

@JMP Label
指定のラベルにジャンプします。

@FLG FlgNo Val
フラグに値を代入します。
31以上の値を指定すると1の位の数値の範囲で乱数を代入、
21以上の値を指定すると1の位の数値をデクリメント、
11以上の値を指定すると1の位の数値をインクリメントします。
ただし、値は0～254の範囲を超えません。
例）
@FLG 13 1
フラグ13に1を代入
@FLG 13 35
フラグ13に0～4の乱数を代入
@FLG 13 21
フラグ13から1をデクリメント(引き算)
@FLG 13 11
フラグ13に1をインクリメント(足し算)

@IF FlgNo Val Label
フラグの値が一致したらラベルへジャンプ。
例）
@IF 3 1 Signavio
フラグ3の値が1だったらラベル *Signavio へジャンプする。

@RUN Filename
新たなシナリオファイルを読み込んで実行します。
例）
@RUN act5.scn
ファイル"act5.scn"を読み込んで実行する。

＊Label
ラベルは先頭にアスタリスク記号を付けて半角英数字で書きます。
@JMP命令の飛び先になります。
例）
＊S4HANA

例）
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
この舘に招かれた。怪しいとは思ったが興味をひかれて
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
<img width="326" height="503" alt="txtavg_httpinfo" src="https://github.com/user-attachments/assets/4eb16663-e352-4830-bf62-4c2cf4af02df" />

シナリオが書けたらコンパイルしてtestavgでテストプレイしてみましょう。
コンパイルしたシナリオファイルをtestavg.exeにドラッグするとそのシナリオファイルから遊べます。
testavg.exeを単独実行すると自動的にopen.scnを読み込んでスタートします。
  
完成したら共有しましょう。
今のところは下記いずれかのメールアドレスにscnファイルをまとめてzip圧縮して送ってください。
kikeroga@gmail.com
tko_soft@yahoo.co.jp
</pre>

共有されるシナリオは以下Webホスト上でタイトルごとにサブフォルダを設けて配置されます。

http://txtavg.the-ninja.jp/

0000～9999まで10000タイトル登録可能なので、じゃんじゃん作って送ってほしいのぜｗ
