# kite-login-relay

Static redirect page for personal broker API apps (Zerodha Kite, Fyers, Dhan). It reads the single-use login code (`request_token`, `auth_code` or `tokenId`) from its own address and hands it to the owner's Telegram bot (phone) or to the local listener on 127.0.0.1 (PC). No server, no storage, no analytics.
