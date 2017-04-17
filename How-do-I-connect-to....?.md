all of these assume Anaconda/Python 3.5 + sqlalchemy

## CAD/RMS
import sqlalchemy, odo, pandas, os, re, math
# user = os.environ['RMS_USER']
user = ""
# pword = os.environ['RMS_PASS']
pword = ""
# host = os.environ['RMS_HOST']
host = ""
# db = os.environ['RMS_DB']
db = ""
rms_engine = sqlalchemy.create_engine('mssql+pymssql://{}:{}@{}/{}'.format(user, pword, host, db))
rms_connection = rms_engine.connect()



## Tidemark
- [install cx_Oracle](https://pypi.python.org/pypi/cx_Oracle/) Windows, 64bit, Python3.5
- install oracle client 12 and add to PATH?

```python
import cx_Oracle
import sqlalchemy
engine = sqlalchemy.create_engine('oracle://USER:PASS@HOST:PORT/DB')
connection = engine.connect()
result = connection.execute('select tablespace_name, table_name from all_tables')
```

