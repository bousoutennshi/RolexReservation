# RolexReservation

ロレックス表参道ブティック「事前来店予約」を**毎週自動応募**するスクリプト。
Playwright(実Chrome)でフォームを自動入力し、reCAPTCHA はプロファイル信頼で
自動通過(画像認証時のみ手動フォールバック)、**SMS認証コードは Mac のメッセージ.app
(`chat.db`)から自動読み取り**して入力します。

> ⚠️ **注意**
> - 予約サイトの利用規約は自動化(bot)を禁止している場合があります。自己責任でご利用ください。
> - reCAPTCHA は Google の判定次第で画像認証が出ることがあり、**完全自動は100%保証できません**。
> - SMS自動読取には **フルディスクアクセス権限** が必須です(下記)。

---

## 構成

| ファイル | 役割 |
|---|---|
| `reserve.py` | メイン。予約フロー全体を自動実行 |
| `sms_reader.py` | `chat.db` から認証コードを読み取る |
| `explore.py` | サイト構造の調査用(通常は使わない) |
| `config.example.toml` | 設定テンプレート(→ `config.toml` にコピーして記入) |
| `config.ginza.toml` | 銀座並木通り店用の設定(火曜13:00、`--config` で切替) |
| `config.shinjuku.toml` | 新宿店用の設定(金曜17:00) |
| `config.osaka.toml` | 大阪店(ヒルトンプラザ大阪 梅田)用の設定(金曜13:00デイトナ・予約タイプ4) |
| `config.nagoya.toml` | 名古屋店(レキシア名古屋栄)用の設定(火曜12:00) |
| `config.yokohama.toml` | 横浜店(そごう横浜)用の設定(水曜12:00)。**予約リクエスト受付終了のため現在は使用停止** |
| `config.nihombashi.toml` | 三越伊勢丹 日本橋店用の設定(金曜13:00)。**予約サービス休止中のため現在は使用停止** |
| `run.sh` | launchd/手動実行のラッパー |
| `com.user.rolexreservation.plist` | 週次スケジュール(LaunchAgent) |

`config*.toml`(`config.example.toml` を除く)と `logs/`、`venv/` は `.gitignore` 済み
(個人情報・成果物はコミットされません)。

### 複数店舗(表参道 / 銀座並木通り / 新宿 / 大阪 / 名古屋。横浜は受付終了、日本橋は休止中)
設定ファイルを店舗ごとに分け、`--config` で切り替えます。`[site].start_url` で開始URLを指定。
表参道と大阪は予約タイプ選択ページを経由し、`[reservation].distinction` で予約タイプを選びます
(大阪は `4` = 来店予約(コスモグラフ デイトナ))。それ以外は開始URLが直接「来店日選択」ページ
(`func_distinction=1` を自動POST)のため、予約タイプ選択は自動でスキップされます。
枠の選び方は設定で変えられます(例: デイトナ枠優先 or 時間優先)。

希望条件は 2026-08-12 時点。東京3店は火/水/金に分散させています。

| 店舗 | 設定ファイル | 希望条件 |
|---|---|---|
| 表参道店 | `config.toml`(既定) | 水曜 13:00(デイトナ枠なし=時間優先) |
| 銀座並木通り店 | `config.ginza.toml` | 火曜 13:00(デイトナ枠なし=時間優先) |
| 新宿店 | `config.shinjuku.toml` | 金曜 17:00(デイトナ枠なし=時間優先) |
| 大阪店 | `config.osaka.toml` | 金曜 13:00 コスモグラフ デイトナ(予約タイプ4・時間優先) |
| 名古屋店 | `config.nagoya.toml` | 火曜 12:00(デイトナ枠なし=時間優先) |
<!-- 受付終了のためコメントアウト(2026-12-24)
| 横浜店(そごう横浜) | `config.yokohama.toml` | 水曜 12:00(デイトナ枠なし=時間優先。2026-12-02 追加) |
-->
<!-- 休止中のためコメントアウト(2026-11-14)
| 三越伊勢丹 日本橋店 | `config.nihombashi.toml` | 金曜 13:00(デイトナ枠なし=時間優先) |
-->

```bash
./venv/bin/python reserve.py                                # 表参道店(水曜13:00)本番
./venv/bin/python reserve.py --config config.ginza.toml     # 銀座並木通り店(火曜13:00)本番
./venv/bin/python reserve.py --config config.shinjuku.toml  # 新宿店(金曜17:00)本番
./venv/bin/python reserve.py --config config.osaka.toml     # 大阪店(金曜13:00デイトナ)本番
./venv/bin/python reserve.py --config config.nagoya.toml    # 名古屋店(火曜12:00)本番
# ./venv/bin/python reserve.py --config config.yokohama.toml  # 横浜店(水曜12:00)本番 ※受付終了
# ./venv/bin/python reserve.py --config config.nihombashi.toml # 三越伊勢丹 日本橋店(金曜13:00)本番 ※休止中
# 各店とも --dry-date(空き確認・送信なし)/ --no-submit(安全テスト)を付与可能
```

> **横浜店(そごう横浜)は 2026年12月20日(日)をもって来店予約リクエストの受付を終了**しました。
> 2027年1月3日(日)以降は、直接来店した順に店内へ案内されます(再開の案内はなし)。
> 上の表と実行例はコメントアウトし、`config.yokohama.toml` は再開に備えて残しています。

> **三越伊勢丹 日本橋店は 2026年11月時点で来店予約サービスを休止中**(リクエストフォームのメンテナンスのため。
> 再開時期は未定)。上の表と実行例はコメントアウトし、`config.nihombashi.toml` は再開に備えて残しています。

> **銀座本店(`/ginza/reservation`)は 2026年8月23日(日)ご来店分をもって事前来店予約サービスを終了**
> しました。以後は**並木通り店(`/namiki/reservation`)**が対象で、`config.ginza.toml` は移行済みです。

> **大阪店のデイトナは別の予約タイプ「来店予約(コスモグラフ デイトナ)」**(`distinction = "4"`)です。
> 2026年11月19日時点で、通常の日時一覧からデイトナ枠(旧 11:15 / 13:15 / 15:15)は無くなり、
> タイプ4の枠は 11:00 / 13:00 / 15:00 です。全店とも `time_priority_keywords = []`(キーワード優先を無効化)にし、
> `preferred_weekdays` と `preferred_times` で曜日・時間を指定します。

> **lexia系(並木通り / 新宿 / 名古屋)は水曜が空き日に出ません**(水曜定休と思われる)。表参道は木曜が
> 出ません。希望曜日が空き日に無いと `preferred_weekdays` は効かず、最先の空き日にフォールバックします。

> (受付終了前の記録)**横浜店(そごう横浜)**はそごう・西武系の別ドメイン(`reservation.rolexboutique-sogo-seibu.jp/yokohama/reservation`)です。
> 開始URLが直接「来店日選択」ページで、フォームの構成は既存店と同じです。2026-12-02 時点の枠は
> 毎日 12:00 / 14:00 の2枠で、水曜も空き日に出ます。表参道店(水曜13:00)と同じ水曜を狙うため、
> 両方当選すると同じ日に重なる点に注意してください。
> 受付期間は毎週月曜〜日曜の1週間で、2週先の月〜日分が対象です(例: 12/14〜12/20 来店分は
> 11/30〜12/06 受付)。**受付期間内はお一人様1回限り**で、重複したリクエストは全て無効になるため、
> 同じ期間に2回応募しないでください。

> 大阪店は**リクエスト受け付け時間帯が限られています**。期間外は「リクエスト受け付け停止中」
> ページになり、スクリプトは次回受け付け開始日時をログに出して終了します(エラーではありません)。
> 受付期間は毎週水曜 10:00〜次の日曜 23:59(2週先の月〜日分)で、**受付期間内はお一人様1回限り**です。
> 重複したリクエストは全て無効になるため、同じ期間に通常とデイトナの両方へ応募しないでください。

---

## セットアップ

### 0) 依存(クローン直後のみ)
```bash
cd /Users/myokota/git/bousoutennshi/RolexReservation
python3 -m venv venv
./venv/bin/python -m pip install -U pip playwright
./venv/bin/python -m playwright install chromium
```

### 1) 設定ファイル
```bash
cp config.example.toml config.toml
```
`config.toml` を開き、氏名・カナ・生年月日・**実在する自分の携帯番号**(SMSが届く番号)・
メール・希望日時を記入。

### 2) フルディスクアクセス(SMS読取の必須権限)
システム設定 →「プライバシーとセキュリティ」→「フルディスクアクセス」で次を追加・ON:

- **手動実行に使うターミナル.app(または iTerm)**
- **launchd 用に python 本体**:`+` → `⌘⇧G` で下記を貼り付けて追加
  ```
  /opt/homebrew/Cellar/python@3.14/3.14.3_1/Frameworks/Python.framework/Versions/3.14/bin/python3.14
  ```
  ※ `brew upgrade` で python のパスが変わったら再登録が必要です。

確認:
```bash
./venv/bin/python sms_reader.py --since 600   # エラーが出なければOK
# 携帯にSMSを送って↓で到着→コード抽出をテスト
./venv/bin/python sms_reader.py --wait 60
```

### 3) ブラウザプロファイルを育てる(reCAPTCHA対策)
```bash
./venv/bin/python reserve.py --setup-profile
```
開いた Chrome で **Google にログイン**し、数分間ふつうに閲覧してから Enter。
これで「私はロボットではありません」がクリックだけで通過しやすくなります。

### 4) 安全テスト(送信なし)
```bash
./venv/bin/python reserve.py --no-submit
```
①予約タイプ →②日時選択 →③入力 →reCAPTCHA まで進み、**確認ボタン直前で停止**。
`logs/page_03c_before_submit.png` で入力内容と reCAPTCHA 通過(緑チェック)を確認。

### 5) 本番テスト(実際に1件応募)
```bash
./venv/bin/python reserve.py
```
最後まで自動実行(SMS自動入力含む)。`logs/page_07_done.png` で完了を確認。

### 6) 週次スケジュール(完全自動運用)
`com.user.rolexreservation.plist` の `Weekday/Hour/Minute` を希望の曜日・時刻に編集
(画像認証が出ても対応できる、在席しやすい時間帯を推奨)。
```bash
cp com.user.rolexreservation.plist ~/Library/LaunchAgents/
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.rolexreservation.plist
# 即時テスト:
launchctl kickstart -k gui/$(id -u)/com.user.rolexreservation
# 解除:
# launchctl bootout gui/$(id -u)/com.user.rolexreservation
```

> Mac はスケジュール時刻に**起動・ログイン状態**である必要があります(スリープ不可)。
> 必要なら「システム設定 > エネルギー/バッテリー」で指定時刻に自動起動を設定してください。

---

## ログ / トラブルシュート

- 実行ログ: `logs/run_YYYYMMDD_HHMMSS.log`、launchd: `logs/launchd.*`
- 各ステップのスクショ/HTML: `logs/page_*.png` / `logs/page_*.html`
- **空き日付なし**: 抽選枠が未公開の時間帯。スケジュール時刻を調整。
- **確認ページに進めない**: 電話番号が無効、または reCAPTCHA 未通過。`logs/page_03*` を確認。
- **SMSコード取得失敗**: フルディスクアクセス未許可、または転送未着。
  `sms_reader.py --since 600` で受信が見えるか確認。`config.toml` の `sms.sender_contains`
  や `code_regex` を調整。
- **reCAPTCHA画像認証が毎回出る**: `--setup-profile` でGoogleログイン/閲覧を増やす。
  `config.toml` の `recaptcha.human_fallback_seconds` を長めに。

## 設定の要点(config.toml)
- `reservation.preferred_dates` / `preferred_weekdays` / `preferred_times` で希望枠の優先順を指定。
- `browser.headless=false` 推奨(reCAPTCHA対策)。
- `recaptcha.human_fallback_seconds` 画像認証時に手動対応を待つ秒数(0で待たない)。
- `sms.poll_seconds` / `lookback_seconds` / `code_regex` / `sender_contains` でSMS取得を調整。
