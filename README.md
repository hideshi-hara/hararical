# HarariCal Web（試作版）

Google カレンダーと同期するウェブ版 HarariCal の試作。GitHub Pages で公開する前提。
データは各ユーザーの Google アカウント側にあり、このリポジトリには予定データも秘密情報も含まれない（クライアント ID は公開識別子）。

## セットアップ手順

1. Google Cloud Console（プロジェクト precise-machine-491110-u5）→ Google Auth Platform → Clients → Create client → **Web application**
   - 名前: MyCalendarApp Web
   - Authorized JavaScript origins: `https://hideshi-hara.github.io`
   - 発行されたクライアント ID を控える
2. GitHub に public リポジトリ `hararical` を作成し、このフォルダのファイルをすべてアップロード
3. リポジトリ Settings → Pages → Source: Deploy from a branch / main / root を選択
4. `index.html` の先頭 `GOOGLE_CLIENT_ID` を 1 のクライアント ID に書き換えて再アップロード
5. 公開 URL: https://hideshi-hara.github.io/hararical/
   - サインインできるのは OAuth 同意画面（Testing）のテストユーザー登録済みアカウントのみ

## 試作版の範囲

- サインイン / カレンダー一覧取得 / 表示範囲の同期（開くたびに最新化）
- グリッド表示（1〜14日切替）/ タイムライン表示
- 累積表示（キーワード・目標・週の開始曜日と時刻を設定で変更、この端末のブラウザ内に保存）
- タップで詳細、長押し+ドラッグで移動（タイムラインは上下端で伸縮）、空白の長押しで新規作成、編集・削除
- 通常のドラッグは画面スクロール（操作の競合を避けるため、ドラッグ開始は長押し時のみ）

## 本実装で残るもの

- 複数 Google アカウント、iCal 購読（CORS 中継が必要）、オフライン編集、複数ルール、繰り返し予定の範囲編集UI など
