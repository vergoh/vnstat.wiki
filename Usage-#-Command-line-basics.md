The basic command line command for vnStat is `vnstat` followed by either one or more optional parameters. The plain minimum is just `vnstat` which will by default show a summary of the previous and current month and day for the interface with most traffic. Most commonly used options are available with `vnstat --help` while `vnstat --longhelp` can be used to get an extended list containing also less used options. The man page contains longer documentation for each option.

## Interface selection

By default, if the `Interface` option in the configuration file is empty, executing `vnstat` will select the interface with the highest total traffic. For environments with only one interface or only one interface configured to be monitored, this will automatically result in the one and only interface getting always used resulting in no need of specifying an interface for commands.

A specific interface can be defined either by using the `-i` / `--iface` option or by defining the interface as the last option. For example, all of the following produce the same result for getting the summary for interface eth1:

- `vnstat eth1`
- `vnstat -i eth1`
- `vnstat --iface eth1`
- `vnstat --interface eth1`

Some outputs also support combining the data of multiple interfaces together using the `+` operator even if the interfaces aren't physically related. For example, with interfaces eth0 and eth1 this could be done using the command `vnstat eth0+eth1` (or any other other syntax examples shown above).

## Output content selection

vnStat supports time periods of 5 minute, hourly, daily, top days, monthly and yearly. The following optional parameters can be used to select between these list format options:

- `-5` or `--fiveminutes` - 5 minutes output
- `-h` or `--hours` - hours output
- `-d` or `--days` - days output
- `-t` or `--top` - top days output
- `-m` or `--months` - months output
- `-y` or `--years` - year output

An optional numeric parameter can be added after each selection for defining up to how many items from the database is listed. For example, `-d 7` would show the last 7 days and `-h 12` the last 12 hours. `0` can be used to output all the entries from the database for the selected list outputs, for example `-5 0`.

In addition the hours output is also available for the last 24 hours using ascii graphics with `-hg` or `--hoursgraph`.

## Output time range selection

By default, the list outputs will show the last N entries of each time period. vnStat however supports also options `-b` / `--begin` and `-e` / `--end` for defining a specific time range for the query. For both options the parameter needs to be either in `YYYY-MM-DD HH:MM` or `YYYY-MM-DD` format (YYYY = year with 4 digits, MM = month with 2 digits, DD = day with 2 digits, HH = hour with 2 digits (00-23), MM = minutes with 2 digits).

This can be, for example, used for getting the daily list output for the ongoing week (with the assumption in this example that the last day of the week is Sunday):

```text
vnstat --days --begin $(date --date "Sunday - 6 days" +"%Y-%m-%d") --end $(date --date "Sunday" +"%Y-%m-%d")
```
## Real time monitoring modes

vnStat has two modes for real time monitoring of interfaces without using the database as data source. These modes (`-l` / `--live` and `-tr` / `--traffic`) have been documented with more details on the page [Real time monitoring modes](Usage-%23-Real-time-monitoring-modes).

## Limit alerts

vnStat can produce an alert when a used defined limit ("quota") has been reached using the `--alert` option. See [Limit alerts](Usage-%23-Limit-alerts) for more details.

## Machine readable outputs

Three machine readable outputs are available:

- `--json` - json format
- `--xml` - xml format
- `--oneline` - single line semicolon (`;`) separated fields
