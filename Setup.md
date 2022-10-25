Minimum changes needed

- Apcupsd:
```
UPSNAME {InsertName}
NETSERVER on
NISIP 0.0.0.0
NISPORT 3551
```

- Telegraf:
```toml
[agent]
  interval = "30s"
[[outputs.influxdb_v2]]
  ## Point to your influxdb container
  urls = ["http://influxdb:8086"]
  ## insecure_skip_verify = true
  ## Token for authentication.
  token = "{TokenFromInflux}"
  ## Organization is the name of the organization you wish to write to; must exist.
  organization = "{OrgFromInflux}"
  ## Destination bucket to write into.
  bucket = "telegraf"

[[inputs.apcupsd]]
  # A list of running apcupsd server to connect to.
  # If not provided will default to tcp://127.0.0.1:3551
  servers = ["tcp://{apcupsdHost}:3551"]

  ## Timeout for dialing server.
  timeout = "5s"
```

InfluxDB downsample task:  
Original bucket should have data retention set to 7 days, if you want to change it chage it everywhere.
```flux
import "influxdata/influxdb/schema"
import "types"
import "date"

option task = {name: "Telegraf Down Daily", every: 1d}

sourceBucket = "telegraf"
rangeEnd = date.sub(d: 7d, from: now())
rangeStart = date.sub(d: task.every, from: rangeEnd)
aggWindow = 1h
destBucket = "telegraf_ds"
destOrg = "Sage inc"

data =
    from(bucket: sourceBucket)
        |> range(start: rangeStart, stop: rangeEnd)
        |> filter(fn: (r) => r["_measurement"] == "apcupsd")

// |> group(columns: ["_field"])
nonNumericData =
    data
        |> filter(fn: (r) => types.isType(v: r._value, type: "string") or types.isType(v: r._value, type: "bool"))
        |> aggregateWindow(every: aggWindow, fn: last, createEmpty: false)

numericData =
    data
        |> filter(fn: (r) => types.isType(v: r._value, type: "int") or types.isType(v: r._value, type: "float"))
        |> aggregateWindow(every: aggWindow, fn: mean, createEmpty: false)

union(tables: [nonNumericData, numericData])
    //     |> schema.fieldsAsCols()
    //     |> yield()
    |> to(bucket: destBucket, org: destOrg)
```