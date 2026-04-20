# 集中切れログ PWA

## 中身
- `index.html` : 本体
- `manifest.webmanifest` : ホーム画面用設定
- `sw.js` : オフライン用 Service Worker
- `icons/` : アイコン

## iPhone のホーム画面で使う手順
1. このフォルダを GitHub リポジトリに置く
2. GitHub Pages を有効化する
3. iPhone の Safari で公開URLを開く
4. 共有 → **ホーム画面に追加**
5. ホーム画面のアイコンから起動

## GitHub Pages で公開する最短手順
1. GitHubで新しい public リポジトリを作る
2. このフォルダの中身をアップロード
3. GitHub の **Settings → Pages**
4. **Build and deployment** で **Deploy from a branch**
5. Branch を `main` / folder を `/root` にして Save
6. 数分後に公開URLが出る

## データ保存の仕様
- 記録データは **端末内の IndexedDB** に保存
- CSV は Excel 用の出力
- JSON はバックアップ・移行用
- 端末初期化や Safari のサイトデータ削除をすると消える可能性あり
- 別端末とは自動同期しない

## 将来の拡張候補
- iCloud / Supabase / Google Sheets への同期
- 原因タグ集計
- 編集機能
- パスコード保護