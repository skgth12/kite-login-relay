# kite-login-relay

Static redirect page for a personal Kite Connect app. It reads the single-use `request_token` from its own address and hands it to the owner's Telegram bot (phone) or to the local listener on 127.0.0.1:8004 (PC). No server, no storage, no analytics.
