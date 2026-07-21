# iパス合格ロード（PWA）

ITパスポート（iパス）合格まで伴走する、弱点追い込み型の学習アプリ。
単一HTML＋Service Workerのオフライン対応PWA。GitHub Pagesで配信。

## iPhoneでアプリとして使う

1. Safariで公開URLを開く
2. 共有ボタン（□に↑）→「ホーム画面に追加」
3. ホームのアイコンから全画面で起動。初回読み込み後はオフラインでも動作

学習の進捗・弱点・記録は端末のブラウザ内（localStorage）に保存される。

## 中身

| ファイル | 役割 |
|---|---|
| `index.html` | アプリ本体（HTML/CSS/JS＋教材・問題データを内包） |
| `manifest.webmanifest` | PWAマニフェスト |
| `sw.js` | Service Worker（オフラインキャッシュ） |
| `icon-*.png` | アプリアイコン |

## 更新のしかた

`index.html` 等を差し替えて push すると Pages が再ビルドされる。
オフラインキャッシュを確実に切り替えたいときは `sw.js` の `CACHE` の版数（`ipass-road-vN`）を上げる。
