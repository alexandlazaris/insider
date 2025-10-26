# insider

https://osquery.io/ - treats your operating system as a sql database


- [Experience so far](#experience-so-far)
- [Operating system tables](#operating-system-tables)
- [Example commands](#example-commands)
  - [users](#users)
  - [cpu\_info](#cpu_info)
  - [fan\_speeds\_sensors](#fan_speeds_sensors)
  - [homebrew\_packages](#homebrew_packages)
- [Interactive json viewers used](#interactive-json-viewers-used)


## Experience so far

Installed for Mac as first run and start interactive cli using `osqueryi`.

If you're looking to extract and read deep system or network information using direct SQL, this is a handy tool. The documenation is clear and the cli is simple enough to use. 

I wouldn't use this as my day to day task to get homebrew packages (instead of `brew list` for example) or reading logged in user accounts. 

## Operating system tables

table docs: https://osquery.io/schema/5.19.0/

![tables](./tables.png)



## Example commands

list all tables: `.tables`

### users
`osqueryi --json_pretty "SELECT * FROM users;" | ijq`

![ijq](./ijq-example.png)

### cpu_info

```
osqueryi --json_pretty "SELECT * FROM cpu_info;"
[
  {
    "address_width": "64",
    "cpu_status": "",
    "current_clock_speed": "",
    "device_id": "CPU0",
    "logical_processors": "8",
    "manufacturer": "Apple",
    "max_clock_speed": "3204",
    "model": "Apple M1",
    "number_of_cores": "8",
    "number_of_efficiency_cores": "4",
    "number_of_performance_cores": "4",
    "processor_type": "3",
    "socket_designation": ""
  }
]
```

### fan_speeds_sensors

```
osqueryi --json_pretty "SELECT * FROM fan_speed_sensors;"
[
  {
    "actual": "1702",
    "fan": "0",
    "max": "4499",
    "min": "1700",
    "name": "0",
    "target": "1700"
  }
]
```


### homebrew_packages

Useful only on Mac.

```
osqueryi --json_pretty "SELECT * FROM homebrew_packages;"
```


## Interactive json viewers used

- jq
  - https://jqlang.org/download/
- ijq
  - https://codeberg.org/gpanders/ijq
  - https://formulae.brew.sh/formula/ijq