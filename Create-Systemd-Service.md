Systemd is a system and service manager for Linux operating systems. A service unit (a `.service` file) encodes information about a process controlled and supervised by `systemd`. For this project, it can be used to automatically launch the application upon boot up, or to easily manage it and run it in the background.

**Step 1**: Create the service file using your preferred text editor. Example: 
```sh
nano led-stock-ticker.service
```

**Step 2**: Populate the service file with the contents below. You will need to replace:
1. `TICKER_ARGS`: The parameters/flags that apply for your setup
2. `WorkingDirectory`: the directory where the project is located at in your device

```
[Unit]
Description=LED Stock Ticker
Wants=network-online.target time-sync.target
After=network.target network-online.target time-sync.target

[Service]
Environment="TICKER_ARGS=--led-gpio-mapping=adafruit-hat --led-cols=64 --led-rows=32 --led-slowdown-gpio=4 --debug"
WorkingDirectory=/home/pi/led-stock-ticker
ExecStart=/usr/bin/python3 main.py $TICKER_ARGS
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Step 3**: Save the service file


**Step 4**: Move the file
```sh
sudo mv led-stock-ticker.service /lib/systemd/system
```

**Step 5**: Enable the service
```sh
sudo systemctl enable led-stock-ticker.service
```

**Step 6**: Restart your Pi
```sh
sudo reboot
```

The service is useful to quickly `start`, `restart`, check `status`, or `stop` the application
```sh
sudo service led-stock-ticker start
sudo service led-stock-ticker restart
sudo service led-stock-ticker status
sudo service led-stock-ticker stop
```

**Notes:**

If you just want the service for easy management and don't want automatic restarts, remove the `Restart` and `RestartSec` lines from the service files.