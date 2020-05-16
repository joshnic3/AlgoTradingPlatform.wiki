## Manual Run
### Command Template
`python3 <repo>/strategy_executor.py <parameters>`

### Staging Test Run Command
`python3 $ATP/strategy_executor.py -r $DRIVE -e staging -x $DRIVE/staging/strategies/demo.xml -m simulate`

### Parameters
* `--environment`
* `--root_path`
* `--xml_file`
* `--mode`
* `--job_name` (_optional_) Used only for scheduled runs.
* `--debug` (_optional_) Toggles several debugging tools.