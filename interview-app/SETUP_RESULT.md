# セットアップ結果（Windows実機）

- 実施日時：2026-12-05 21:38 +09:00（初回作業開始：2026-11-28）
- PCスペック：AMD Ryzen 5 5625U with Radeon Graphics ／ AMD Radeon (TM) Graphics ／ 約15.35 GB

## 手順ごとの結果
1. Python：Python 3.14.5（3.11以上の要件を満たしており導入済み・成功）
2. setup_windows.bat：成功
   - `pause` による入力待ちを避けるため、`scripts\setup_windows.bat` 内の各手順を直接実行した（`.venv` 作成、`pip` アップグレード、`requirements.txt` インストール、`PyAudioWPatch-0.2.12.9` インストール、`faster-whisper` の `base` モデル事前ダウンロード `whisper base OK`）。
3. Ollama：導入済み・モデル取得成功
   - バージョン：`0.40.19`
   - 選択モデル：`qwen2.5:3b-instruct-q4_K_M`（サイズ 1.9 GB、`ollama list` にて存在を確認）
   - 判断理由：物理メモリが約 15.35 GB（16 GB 未満）のため、指示書に従い 3b モデルを選択し、サーバー起動時に環境変数 `ISA_OLLAMA_MODEL=qwen2.5:3b-instruct-q4_K_M` を設定した。
   - 補足：`ollama` クライアント単体実行時の自動起動（GUIアプリ側）では `Failed to start: Unable to init instance: Unspecified error` となる場合があるが、`ollama serve`（`start_windows.bat` が使用するCLI起動）では正常に起動・応答することを確認した。
4. サーバー起動・状態API：成功（トップページ `http://localhost:8765` も HTTP 200 を確認）
```json
{
  "whisper_available": true,
  "whisper_model": "base",
  "ollama_available": true,
  "ollama_model": "qwen2.5:3b-instruct-q4_K_M",
  "generator": "ollama",
  "embedder": "tfidf-char-ngram",
  "vad": "energy",
  "platform": "nt"
}
```
5. スモークテスト：
   - (a) 検索：成功。`POST /api/qa` でテスト用想定問答（「退職理由を教えてください」）を登録後、`POST /api/qa/search` に `{"query": "転職を決意した背景を教えてください。"}` を送信し、先頭にヒットした（`score: 0.6761`、`elapsed_ms: 2.7`）。
   - (b) 手動入力での回答表示：成功（WebSocket `ws://localhost:8765/ws/{session_id}?token=...` 接続で代替確認）。
     - `POST /api/sessions` でセッション作成後、`manual-input` に `{"text": "退職理由を教えてください", "force": true}` を送信し、登録済み想定問答による `answer_start`（`source_kind: "registered"`, `score: 1.0`）・`answer_points`・`answer_chunk`・`answer_supplement`・`answer_done` を受信した。
     - あわせて未登録質問 `{"text": "自己PRをお願いします", "force": true}` も送信し、Ollama（`qwen2.5:3b-instruct-q4_K_M`）による `answer_start`（`source_kind: "ai"`）・`answer_followups`・`answer_points`・ストリーミング `answer_chunk`・`answer_supplement`・`answer_done` の受信を確認後、`POST /api/sessions/{session_id}/end` でセッションを終了した。
   - (c) ループバック文字起こし：デバイス検出および開始・停止APIまで成功（実音声での文字起こしは未実施）。
     - `GET /api/audio/devices` で `スピーカー (Realtek(R) Audio) [Loopback]` を検出し、`POST /api/sessions/{session_id}/audio/start`（`kind=wasapi_loopback`）で `{"started":true,"kind":"wasapi_loopback","role":"interviewer"}`、`audio/stop` で `{"stopped":true}` を確認した。
     - CLI環境から YouTube 等の音声を実再生しながらのリアルタイム文字起こし確認までは環境上の理由で未実施。

## 残った問題
- 実機のスマートフォン端末を用いたカメラでの QR コード読み取り確認（PC側エージェントからは実機スマホを操作できないため未実施。LAN IP 経由の QR 生成・WebSocket 到達・2クライアント同期は下記追記の通り確認済み）。

## 追記：追加検証結果（2026-12-06）

### 1. 起動スクリプトの修正（`scripts/start_windows.bat`）
- `call .venv\Scripts\activate.bat` の直後に、`if not defined ISA_OLLAMA_MODEL set ISA_OLLAMA_MODEL=qwen2.5:3b-instruct-q4_K_M` を追記し、コミット・push 済み（`5d8cb9e`）。
- 環境変数未設定のまま `scripts\start_windows.bat` を起動し、`/api/system/status` にて `"ollama_model": "qwen2.5:3b-instruct-q4_K_M"`、`"generator": "ollama"` で起動することを確認した。

### 2. 実音声での WASAPI ループバック文字起こしテスト
- **発見・修正した不具合（`app/vad.py`）**：
  - 初回テスト時、`WasapiLoopbackSource`（48kHz→16kHz リサンプリング後 1 チャンク 341 サンプル）に対し、`Segmenter.feed()` が 1 フレーム長（480 サンプル）未満のチャンクを余りバッファに保持せず読み飛ばしていたため、ループバック音声が文字起こしに一切流れない問題を確認した。
  - `Segmenter` に余りサンプルバッファ（`self._rem`）を追加してチャンク境界をまたいで 480 サンプル単位で処理するよう修正し、単体確認（341 サンプル×100＋無音60で発話区間確定）のうえ再テストを実施した。
- **再テスト結果（`Microsoft Haruka Desktop` 日本語音声 約49.3秒を再生しながら計測）**：
  - リアルタイム文字起こし：成功（`transcript_interim` 10件、`transcript_final` 4件を受信）。
  - 質問判定・回答生成・表示：成功。
    - 非質問の挨拶（「本日はお忙しい中〜これからいくつかの質問をさせていただきます。」）は `question_skipped` として適切にスキップ。
    - 質問（「まず最初に簡単な自己紹介と〜」「次に今回の転職を決意された〜」）で回答生成イベント（`answer_start` / `answer_points` / `answer_chunk` / `answer_done`）を受信。
    - 未登録質問（「これまでの仕事の中で、一番工夫して成果を出した経験は何ですか?」）では Ollama（`qwen2.5:3b-instruct-q4_K_M`）による `source_kind: "ai"` の要点・ストリーミング回答生成を確認（なお、CPU環境で AI 回答生成が逐次実行中の間に再生された最終文は終了待機内に発火しなかったが、ストリーミング中の動作を確認）。
  - 停止・終了：`POST /api/sessions/{sid}/audio/stop`（`{"stopped":true}`）および `POST /api/sessions/{sid}/end`（`{"ended":true}`）が正常終了することを確認した。

### 3. スマホ接続の確認（LAN 経由同期・QR 生成）
- QR コード生成：`GET /api/sessions/{sid}/qr?base=http://192.168.11.5:8765` で HTTP 200・PNG 画像（1153 bytes）が返ることを確認した。
- LAN 接続・同期確認：PC の Wi-Fi IPv4 アドレス（`192.168.11.5:8765`）宛に HTTP（`GET /` → 200）および 2 台目クライアントとしての WebSocket（`ws://192.168.11.5:8765/ws/{sid}?token=...`）で接続でき、PC 側クライアントと同一の `transcript_interim`・`transcript_final`・`question_skipped`・`answer_*` イベントがリアルタイムに完全一致で配信されること（`SYNC_MATCH: True`）を確認した。
- 実機スマートフォンのカメラで画面の QR コードを読み取る操作自体は、ユーザー側実機での最終確認が必要。
