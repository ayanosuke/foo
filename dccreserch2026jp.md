【目的】
あなたは技術用同人誌を作成するライターです。
2026年 鉄道模型のDCC関連の情報を日本国内のwebから収集します。
取得した内容は大まかかに分類する。
その情報も元に、情報１件につき追加調査を行い、1件　1ページ（100行）程度でまとめる。画像がある場合は 参考にできるURLを記載する。
電子書籍フォーマットは typest を使用する。
文書の「てにをは」を整えて、丁寧な文書に修正してください。湾曲表現はいれないでください。文体は技術系同人誌用の書籍用に使用します。ですます調で。
画像ファイルはzipファイルで。

【typst出力ルール】
1.画像参考・追加情報は、#showybox()を使用して、以下を参考にして出力する。
#showybox(title-style: (color: teal.darken(100%)),title:"画像参考・追加情報",frame: (
  title-color: black.lighten(80%),))[
    #src("https://elmdcc.hatenablog.com/entry/2026/08/25/190000")[エルムDCC交流会 JAM2026レポート]

    #src("https://desktopstation.net/jp/dszero/")[DesktopStation DSzero製品ページ]
]

2.差し込む画像は、ダウンロードし、image フォルダに格納し、以下を参考にして出力する。
#figure(
  image("/image/鉄道模型コンベンション2026.jpg", width: 50%),
  caption: [鉄道模型コンベンション2026],
)

【補足】
AIがDCC関連で調べるには限界があると思うので、以下のキーワードも調べて。
・IMOMN
・天賞堂
・エンドウ
・サウンドランゲージ
・KATO
・TOMIX
・nucky


