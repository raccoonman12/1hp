# 絶体絶命モンスター

HP1でくいしばり、「ハチマキ覚醒」で逆転を狙うスマホ縦画面向け7連戦コマンドRPG（PWA対応・オフライン動作可）。

## 特徴
- **7連戦＋無限モード**: 1戦目スライムボンから全16種のランダム中ボスを経て、7戦目「まおうゾウ」へ挑戦。
- **くいしばり＆ハチマキ覚醒**: ゲージを3つ溜めるとHP1で必殺技を1回耐え、直後の1ターンだけ攻撃が必中＆威力1.4倍に覚醒。
- **オリジナル19技＆お守りビルド**: 勝利ごとに技ドラフトとお守りで自分だけの戦術を構築。
- **戦績シェア対応**: リザルト画面からテキストコピー＆戦績カード画像（PNG）をワンタップ保存。
- **PWA対応**: スマホの「ホーム画面に追加」でアプリのように全画面＆オフラインで遊べます。

## GitHub Pagesでの公開手順
1. GitHubで新しいリポジトリ（例：`zetsumei-monster`）を作成します（Public）。
2. このフォルダ内の全ファイル（`index.html`, `manifest.json`, `sw.js`, `ogp.png`, `favicon.ico`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png`, `.nojekyll`, `README.md`）をリポジトリのルートにアップロードします。
3. リポジトリの **Settings → Pages → Build and deployment** で Branch を `main` / `/ (root)` にして **Save** を押します。1〜2分で `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます。

> SNS（X / LINE）でOGP画像を確実に表示したい場合は、公開URL確定後に `index.html` 内の `og:image` / `twitter:image` の `./ogp.png` を `https://<ユーザー名>.github.io/<リポジトリ名>/ogp.png` に書き換えるとより確実です。
