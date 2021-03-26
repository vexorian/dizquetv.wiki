This configures dizqueTV as a service that starts automatically on boot and restarts when it crashes.

First save file `/usr/bin/dizquetv.sh`

```
#!/usr/bin/bash
cd (dizquetv folder)
./dizquetv-linux-x64 --port 8000 --db ./dizquetv
```

Set the executable permission

`sudo chmod +rx+rx+rx /usr/bin/dizquetv.sh`

Set the file /etc/systemd/system/dizquetv.service

```
[Unit]
Description=Dizquetv

[Service]
Type=simple
RemainAfterExit=false
ExecStart=bash /usr/bin/dizquetv.sh
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Reload systemctl daemon

```
sudo systemctl daemon-reload
```

Enable dizquetv

```
sudo systemctl enable dizquetv
```

Start service

```
sudo service dizquetv start
```


Stop service

```
sudo service dizquetv start
```

Read logs

```
journalctl -fu dizquetv
```

