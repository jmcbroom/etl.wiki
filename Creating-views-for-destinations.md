# Socrata

## Date

This has to be sent up as a [ISO 8601 string](https://en.wikipedia.org/wiki/ISO_8601): `2017-10-27T06:00:00Z`.

Cast the timestamp to `text` and do a replace/concat to get there:

```
case when permit_completed is null then null else
     concat(replace(permit_completed::text, ' ', 'T'), 'Z')
end as permit_completed
```

## Floats

Pandas likes to insert `NaN`. Use a case to avoid sending these up:

```
case estimated_cost when 'NaN' then null else estimated_cost end
```

## Location

Use a case here:

```
case when latitude is null then null else
  concat('location (', lat, ',', lng, ')')
end
```

# AGO

ArcGIS Online will determine datatypes from the first 10 rows of any uploaded file. 

## Datetimes

ArcGIS Online expects datetimes in UTC; make sure that the view has a timestamp with [time zone](https://www.postgresql.org/docs/7.2/static/timezones.html) so Postgres can give it UTC and not EST/EDT.

Postgres [datetime types](https://www.postgresql.org/docs/9.1/static/datatype-datetime.html)

```
# attach a time zone to a timestamp without time zone
timezone('EDT', lastclr) as lastclr,
```

## Integers

Make sure your fields are `trim`med:

```
trim(ltrim(closecode, 'F')) as closecode
```



