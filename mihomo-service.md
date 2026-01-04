```sh
[Unit]
Description=Homebrew generated unit for mihomo

[Install]
WantedBy=default.target

[Service]
Type=simple
ExecStart="/opt/homebrew/opt/mihomo/bin/mihomo" "-d" "/opt/homebrew/etc/mihomo"
Restart=on-failure
WorkingDirectory=/opt/homebrew/etc/mihomo
StandardOutput=append:/opt/homebrew/var/log/mihomo.log
StandardError=append:/opt/homebrew/var/log/mihomo.log
```