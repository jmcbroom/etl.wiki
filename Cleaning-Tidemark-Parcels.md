## Context

BSEED currently manages their data in a system called Tidemark, built on Oracle. Unfortunately, this system distorts parcel numbers by dropping the zero digits and adding one or two white spaces. Eg "02001383." is stored as "2 1383." and so on.

We obviously want to clean these up so BSEED's data can join to other parcel-based data. In the past, this was usually done using a very lengthy Excel lookup table. If you're familiar with Python, this is a neater, more programmatic option.

## Solution

This function takes a single parameter - a Tidemark parcel number string - and returns a standardized parcel number string.

```
def clean_pnum(pnum):
    # first, change double spaces to a single white space
    pnum = pnum.replace('  ', ' ')
    
    # it's zeroes; return nothing
    if pnum in ['0', '00', '000']:
        return None
    
    # there's a dot with stuff after it
    if '.' in pnum and pnum[-1] != '.':
        end = pnum[pnum.find('.'):]
        beginning = pnum.split('.')[0]

    # there's a dot at the very end
    elif '.' in pnum and pnum[-1] == '.':
        end = pnum[-1]
        beginning = pnum[:-1]

    # there's a dash with stuff after it
    elif '-' in pnum and pnum[-1] != '-':
        end = pnum[pnum.find('-'):]
        beginning = pnum.split('-')[0]

    else:
        end = ''
        beginning = pnum
    
    # only a few of these cases that don't have a space
    if ' ' not in beginning and len(beginning) == 8:
        return beginning + end

    elif ' ' not in beginning and len(beginning) < 8:
        return beginning.zfill(8) + end
    
    # most will have a space
    if ' ' in beginning:
        ward = beginning.split(' ')[0]
        lot = beginning.split(' ')[1]

        if len(ward) == 1:
            ward = ward.zfill(2)

        return ward + lot.zfill(6) + end
```
### Usage

First, connect to Tidemark as outlined [here](https://github.com/CityOfDetroit/etl/wiki/Connect-to-DBs#tidemark).

Then, query and read Tidemark's `CASE_PARCEL` table into a `pandas` dataframe:
```
import pandas
parcels = connection.execute("select * from CASE_PARCEL")
df = pandas.DataFrame(parcels.fetchall())
df.columns = parcels.keys()
```

Last, apply the function to a column of parcel numbers and store the results in a new column:
```
df['clean_parcel_no'] = df['prc_parcel_no'].apply(lambda x: clean_pnum(x))
```
### Requirements

Assumes Python 3.6