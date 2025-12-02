📘 QS-TLS Stage107 – Application API Layer (Client/Server API)

© 2025 Motohiro Suzuki
Licensed under the MIT License
━━━━━━━━━━━━━━━━━━

📌 概要（Overview）

Stage107 では、これまで構築してきた量子安全通信プロトコル QS-TLS に対して、
アプリケーションから直接利用できる 「Client API」 と 「Server API」 を追加しました。

これにより、アプリ開発者は複雑な暗号処理を意識せずに

client = QSTLSClient()
client.connect()
client.send_message("Hello")
msg = client.recv_message()


のような 高レベルAPI（TLSやSSHと同じ世界） として QS-TLS を利用できます。

🧠 技術的ポイント（Technical Highlights）
🔐 1. 暗号セッションの自動確立

QKD 最終鍵（final_key.bin）

X25519 ECDH 鍵共有

HKDF による AES-256-GCM セッション鍵の導出
→ 全て API 内部で自動実行。

✔ 2. アプリケーション向けミドルレイヤー構築

QSTLSClient

QSTLSServer

2つのクラスでアプリから簡単に暗号通信を開始。

✔ 3. マルチスレッド受信ループ（非同期 recv）

サーバー/クライアントはバックグラウンドで暗号メッセージを処理

アプリ側は recv_message() を呼ぶだけでOK

✔ 4. 安全なメッセージ形式

AES-GCM（改ざん検知付き暗号）

JSONベースの暗号レコード

4byte length-prefixed framing（TLS類似）

✔ 5. QS-TLS の実用レベル化

Stage107 の API 化により、
QS-TLS を“他のアプリケーションに組み込める技術”に昇華しました。

📂 ディレクトリ構成（Project Structure）
stage107/
│
├── crypto_utils.py          # ハイブリッド鍵（QKD+ECDH+HKDF）
├── qs_tls_common.py         # AES-GCM + レコード層
│
├── qs_tls_server_api.py     # ★ 新規：サーバーAPI
├── qs_tls_client_api.py     # ★ 新規：クライアントAPI
│
├── example_server.py        # API使用例（サーバー）
├── example_client.py        # API使用例（クライアント）
│
└── final_key.bin            # QKDが生成した最終鍵（32byte）

▶️ 実行方法（How to Run）
1. サーバー側
cd stage107
python3 example_server.py

2. クライアント側（別ターミナル）
cd stage107
python3 example_client.py

3. 通信例

クライアント側の入力：

あなた > こんにちは


サーバー側の出力：

[App(Server)] Client says: こんにちは


全ての通信は
AES-256-GCM で暗号化 + 改ざん防止
されています。

🧩 API 仕様（簡易版）
🔹 クライアントAPI
from qs_tls_client_api import QSTLSClient

client = QSTLSClient()
client.connect()
client.send_message("Hello")
msg = client.recv_message(timeout=1.0)
client.close()

🔹 サーバーAPI
from qs_tls_server_api import QSTLSServer

server = QSTLSServer()
server.start()
msg = server.recv_message(timeout=1.0)
server.send_message("Hi")
server.close()

🛡 ライセンス（MIT License）
MIT License

Copyright (c) 2025 Motohiro Suzuki

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
(以下略)
