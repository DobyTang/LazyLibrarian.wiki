**Install git**

`sudo apt-get install git-core`

**Change dir to /opt/ and clone git repo**

`cd /opt`

`git clone https://github.com/DobyTang/LazyLibrarian.git`

**Test everything works. You should be able to access on http://localhost:5299**

`python /opt/LazyLibrarian/LazyLibrarian.py`

**Setup autostart**

`sudo adduser --system --no-create-home lazylibrarian`

`sudo chown lazylibrarian:lazylibrarian -R /opt/LazyLibrarian`

`sudo nano /etc/systemd/system/lazylibrarian.service`

**Copy this text into the text file you just opened.**

[Unit]

Description=LazyLibrarian Daemon

After=syslog.target network.target


[Service]

User=lazylibrarian

Group=lazylibrarian

Type=simple

ExecStart=/usr/bin/python /opt/LazyLibrarian/LazyLibrarian.py

TimeoutStopSec=20

KillMode=process

Restart=on-failure


[Install]

WantedBy=multi-user.target

**Start and enable the service**

`sudo systemctl start lazylibrarian.service`

`sudo systemctl enable lazylibrarian.service`

`sudo systemctl status lazylibrarian.service`