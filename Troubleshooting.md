### Can't find environment variable? 
Make sure it's in `~/.env` on the ETL server.

### My environment variable is garbled!
make sure you escape `$` and similar

### Python can't find pandas? 
`cron` jobs need to explicitly call python3 (regular `python` will call system python2)

### `UPSERT` to Socrata is appending! 
You need to declare a row identifier.

### `.sh` scripts are failing in bizarre ways
Make sure you don't have any hidden `/r` lurking; this will show you: 

`od -c update.sh | grep --color=yes "\r"`

I had to retype my shell scripts in `nano` to remove these.