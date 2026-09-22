# エルム DCC 交流会 slack ログルール
- #巡回リストから 1カラム目に * があるスレッドを取得する
- 今日までのログを取得する。
- 2026年7月1日より以前のログは削除する。
- 投稿者と年月日 時刻は、"年月日 時刻 投稿者"の順番に直して出力する。
- github にあるログよりも新しい書き込みがあったら追記する。
- 指定されたURLの掲示板をそのままtypstのtypデータ作成と、画像データのファイルを作成する
ファイル名は、巡回リストの2カラム目の文字をファイル名とする。
-　画像ファイルはGithubにpuahできないので、zip化し、別途ダウンロードする

# 巡回リスト、1カラム目に*があるスレッドを取得する
*,ccmc運転会 , https://app.slack.com/client/T037WL67S5C/C038CQF67GF
*,dccイベント情報,https://dcc-tty3620.slack.com/archives/C038TD217M0
-,dccデコーダ-スロットル情報-,https://dcc-tty3620.slack.com/archives/C038CQJK8VD
-,youtube動画,https://dcc-tty3620.slack.com/archives/C038CQQ6F2T
-,general,https://dcc-tty3620.slack.com/archives/C037NMY1GJK
-,その他運転会 , https://dcc-tty3620.slack.com/archives/C038QG3JHEH
-,その他工作,https://dcc-tty3620.slack.com/archives/C038LP47JDU
-,ホビーセンターkato運転会,https://dcc-tty3620.slack.com/archives/C03961F38BT
-,モジュール規格,https://dcc-tty3620.slack.com/archives/C03DJ43371B
-,レイアウト工作,https://dcc-tty3620.slack.com/archives/C03961HLAF3
-,雑談掲示板,https://dcc-tty3620.slack.com/archives/C0380F8BA4D
-,車両工作,https://dcc-tty3620.slack.com/archives/C038QG8G4QM
-,渋谷の運転会,https://dcc-tty3620.slack.com/archives/C037WN3L4QN
-,東神奈川の運転会,https://dcc-tty3620.slack.com/archives/C038TCHMZQB

## 注意
- 2026年7月1日より以前のログは掲載していません。等の余計な文書を追加しない。
- 文書は勝手に変更しない
- 返信があるものは、返信の書き込みも抽出する。
- "年月日 時刻 投稿者"の先頭には、半角イコール＋半角スペース を入れる。
- "年月日 時刻 投稿者"の後ろには \ をつける。実際の改行を入れる。
  改行は \n の文字列で表現せず、実際の改行として出力してください。= で始まる行の直前に、Typstソース上の実際の改行を入れてください。

- 画像は以下のtypで記述する。aaaに画像ファイル、bbbに抽出したファイル名
　画像ファイル名に "/image/"を追記する。
　#figure()の一文は、upload者の文書の後ろに記入する。
    #figure(
        image("/image/aaa", width: 100%),
        caption: [bbb],
    )
- URL は以下のtypで記述する。cccにURL
  #link("") の前の行に、\ を入れて。
    #link("ccc")
- "^_^" は、typst ではエラーになるので、"^\_^" とする。