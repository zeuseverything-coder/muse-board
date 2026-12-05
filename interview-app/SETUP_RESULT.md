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
- 実利用時、`scripts\start_windows.bat` には `ISA_OLLAMA_MODEL` が設定されていないため、メモリ 16 GB 未満のこのPCでは起動前に `set ISA_OLLAMA_MODEL=qwen2.5:3b-instruct-q4_K_M` を設定して起動する必要がある（未設定時は既定の `qwen2.5:7b-instruct-q4_K_M` を参照する）。
- (c) WASAPIループバックでの実音声（動画再生等）を使った文字起こし確認は、対話環境での手動再生確認が別途必要。
