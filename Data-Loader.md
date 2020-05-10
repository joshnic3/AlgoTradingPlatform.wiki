## Manual Run
### Command Template
`python3 <repo>/data_loader.py <parameters>`

### Staging Test Run Command
`python3 $ATP/data_loader.py -e staging -r $DRIVE -x $DRIVE/strategies/data_requirements.xml -j test_run`

### Parameters
* `--environment`
* `--root_path`
* `--xml_file`
* `--job_name` (_optional_) Used only for scheduled runs.
* `--debug` (_optional_) Toggles several debugging tools.

## Required Data XML File
`<required_data>`  
    `<group name="DEMO_DATA_SET" count="6" interval="10" tolerance="2">`  
        `<ticker symbol="JPM"/>`  
    `</group>`   
`</required_data>`