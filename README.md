# hapmap_global — みんなでつくるAI地図アプリ

好きな写真からAIが好みのお店と新しい発見を提案し、ユーザー同士でお気に入りのスポットや写真をリアルタイムに共有できるWeb地図アプリケーションです。

- **公開アプリURL（スマホ推奨）**: https://izuhosuginaka.github.io/hapmap_global/
- **個人完結版（hapmap）**: https://izuhosuginaka.github.io/hapmap/

<p align="center">
  <img src="IMG_1255.png" width="160" alt="hapmap_global アイコン" />
</p>

## 主な特徴

1. **クラウド共有マップ（Supabase連携）**
   - 登録された実在店舗と料理・雰囲気のAI特徴ベクトルを全ユーザー間でリアルタイムに同期・共有します。
2. **写真ベースのAIマッチング＆多腕バンディット探索（ε-greedy法）＋推薦範囲フィルター**
   - ブラウザ上のオンデバイスAI（TensorFlow.js / MobileNet v2）が選んだ写真（最大5枚）の特徴を抽出し、一致度の高い「既存深耕（上位7店舗）」と、冒険度 ε に応じて未知のスポットを抽選する「新規開拓（最大3店舗）」の計最大10件を地図上に提示します。
   - **距離別の推薦範囲フィルター**を搭載しており、「徒歩圏内（1km）」「近場（3km）」「市内・お出かけ（10km）」「全国・制限なし（Global）」の4段階から、今の気分や移動手段に合わせて候補エリアを即座に絞り込めます。
3. **ログイン不要・自分の投稿だけ削除できるセキュリティ設計**
   - Supabaseの匿名認証（Anonymous Auth）とデータベース側の行レベルセキュリティ（RLS）により、煩雑な会員登録なしで即座に利用でき、かつ**自分が登録した店舗・写真のみ削除・編集可能**な安全な権限分離を実現しています。
4. **オンデバイスAIによるセンシティブ画像の事前ブロック**
   - アップロード前にブラウザ内で安全性判定モデル（NSFWJS）によるチェックを実行し、不適切・センシティブな画像の登録を自動的にブロックします。
5. **プライバシー重視の位置情報処理**
   - ユーザーの現在地（GPS）は端末内での距離計算にのみ使用し、外部サーバーへは一切送信しません。また、共有スポットの座標も丸め処理を行って保存します。

## 技術スタック

- **フロントエンド**: HTML5 / CSS3 / Vanilla JavaScript（単一ファイル構成・GitHub Pagesホスティング）
- **地図・周辺店舗検索**: Leaflet.js / OpenStreetMap / Overpass API
- **オンデバイスAI**: TensorFlow.js (`MobileNet v2`) / `NSFWJS`
- **バックエンド・認証・DB**: Supabase（PostgreSQL / Anonymous Auth / Row Level Security）

## Author

- **杉中 出帆（Izuho Suginaka / hapmapps）**
- **note**: https://note.com/izuhosuginaka
- **X (個人)**: https://x.com/izuhosuginaka
- **X (公式)**: https://x.com/hapmap_jp

