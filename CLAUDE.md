# shogo-matome（照合結果まとめ）

五和業務ツール（ITSUWA OPS HUB）の1つ。表紙: https://overbridge038-lnk.github.io/gyomu-network/
公開: https://overbridge038-lnk.github.io/shogo-matome/ （GitHub Pages・main / root）

## このリポジトリについて
- `index.html` が、ツール本体（1ファイル）。以前は gyomu-network の `tools/shogo-matome.html` にあった（2026-11-28 にこのリポジトリへ移した）。
- 表紙は Wi-Fi のとき、この `index.html` の冒頭の「ver 2026-xx-xx」を自動で読んで表示する。**直したら冒頭の ver（日付）を必ず今日の日付にする。**
- Public のため、Apps Script のURL・合言葉・図面・金額・実データは入れない。端末の localStorage に ⚙（表紙）から入れる。

## これまでの経緯と、足した機能（gyomu-network/CLAUDE.md の記録をそのまま移した）
PC。見本データ（作業者名入りの照合記録）は Public のため外した（SAMPLE=null）。charset の宣言を足した。ver 2026-11-18：ドライブから自動読み込み（`shukkaAutoGas` の Apps Script `action=snapshot`・読むだけ・今日は1分ごと）、日付（カレンダー・前後の日）＋開始〜終了時刻で範囲を絞る。`since` は選んだ日の0:00で、Code.gs には「終わり」の指定がないため古い日ほど受け取る量が増える（画面で範囲外は隠す）。通し番号の重複判定に日付を足した

## 決まりごと
- 「仕組み」ではなく、ひらがなの「しくみ」と書く
- 1〜2文字だけ次の行に送られる改行にしない（`word-break:auto-phrase`）
- TPSの考え方を入れる（見える化・あんどん・標準化・ポカヨケ）
- 4言語（日本語・インドネシア語・タガログ語・英語）
- オフラインで動くようにする（現場はWi-Fiが切れる）
