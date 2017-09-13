- Can't find environment variable? Make sure it's in `~/.env` on the ETL server.

- Python can't find pandas? `cron` jobs need to explicitly call python3 (regular `python` will call system python2)