# MoNsoundscape — 音環境アンケート（試作 v1.7.8）

LiSH Challenge Program（Good Life on Earth）の音響介入実験で使う、来場者向けの短い音環境アンケートです。MoN Takanawa・Gateway Park に掲示するQRコードから、スマートフォンで開いて答えます。

## 画面の流れ
1. はじめ：調査の説明と同意
2. 2軸の図：「快適／不快」×「活気がある／活気がない」の図を指でなぞって、いまの音の感じ方を選ぶ
3. 場所に合っているか：「ここの音はこの場所の雰囲気に合っていると思いますか？」を5段階で選ぶ
4. 滞在意向：「この場所にもう少しいたいか」を5段階で選ぶ
5. 回答者について：性別、年代、その場所でしていたこと（複数可）
6. 謝礼（任意）：ボタンでメールアプリを開き、応募用の宛先に空メールを送る。宛先は `CONFIG.gift.mailTo`。`mode=kiosk` では出さない
7. おわり

## ファイル
- `index.html`：アンケート本体（1ファイル。HTML・CSS・JavaScript）

## URLパラメータ
- `?site=MoN` / `MoN_Tatami` / `GatewayPark`：回答した場所（既定は MoN）
- `&lang=en` / `&lang=ja`：最初に出す言語。指定しなければスマホの言語に合わせる（日本語以外は英語）。最初の画面の左上で切り替えられる
- `&mode=kiosk`：店頭の端末用（回答後に最初の画面へ戻る）。既定は `qr`
- `&test=1`：テスト回答として記録
- `&admin=1`：この端末に残っている回答の確認・送り直し・CSV

## 回答の回数
同じスマホ（同じブラウザ）からは、30日間に1回だけ答えられます（`CONFIG.repeatBlockDays`）。場所が違っても合わせて1回です。`mode=kiosk` と `test=1` には制限がありません。

## 記録する項目（スプレッドシートの列の順）
受信時刻, client_time_local, client_time, site, mode, test, valence（-1〜1）, arousal（-1〜1）, intensity, angle_deg, stay（1〜5）, x_px, y_px, grid_px, tap_count, rt_grid_ms, rt_total_ms, session_id, app_version, appropriate（場所に合っているか、1〜5）, gender, age, purpose（質問をやめたので空欄）, activity, lang（ja / en。答えの値は英語の画面でも日本語で保存。複数の答えは `;` 区切り。途中で離れた人は空欄のことがある）

## 回答の保存先
回答はいったん端末（localStorage）に貯めてから送ります。送り先は次のどれかです。
- Google Apps Script のウェブアプリとして公開したとき：`google.script.run.saveResponses(payload)`（GAS側の `Code.gs` は別に管理）
- 別の場所に置くとき：`CONFIG.endpoint` に GAS のURLを入れると POST で送る

## 残っていること
- 質問の項目と文章の最終確認（いまは `CONFIG.draftText: true` で「試作版」と表示）
- `Code.gs`（GAS）を一緒に置く

## 問い合わせ
田中美羽（Good Life on Earth）
