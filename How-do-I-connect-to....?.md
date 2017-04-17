all of these assume Anaconda/Python 3.5 + sqlalchemy

## CAD

## RMS

## Tidemark
- [install cx_Oracle](https://pypi.python.org/pypi/cx_Oracle/) Windows, 64bit, Python3.5
- install oracle client 12 and add to PATH?

```python
import cx_Oracle
import sqlalchemy
engine = sqlalchemy.create_engine('oracle://pplantst:chris@10.208.36.9:1521/tmprod')
connection = engine.connect()
result = connection.execute('select tablespace_name, table_name from all_tables')
```

