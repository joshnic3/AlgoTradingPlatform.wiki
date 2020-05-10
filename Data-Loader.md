## Manual Run
### Command Template
`python3 <repo>/data_loader.py <parameters>`

### Staging Test Run Command
`python3 /home/robot/projects/AlgoTradingPlatform/data_loader.py -e staging -r /home/robot/drive -x /home/robot/drive/strategies/data_requirements.xml -g DEMO_DATA_SET -j test_run`

### Parameters
* `--environment`
* `--root_path`
* `--xml_file`
* `--groups` Comma separated list of data groups to load
* `--job_name` (_optional_) Used only for scheduled runs.
* `--debug` (_optional_) Toggles several debugging tools.

## Required Data XML File
`<required_data>`  
    `<group name="DEMO_DATA_SET" count="6" interval="10" tolerance="2">`  
        `<ticker symbol="JPM"/>`  
    `</group>`   
`</required_data>`