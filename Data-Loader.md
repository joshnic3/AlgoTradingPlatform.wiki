## Manual Run
### Command Template
`python3 <repo>/data_loader.py <parameters>`

### Staging Command
`python3 <repo>/data_loader.py <parameters>`

### Parameters
* `--environment`
* `--root_path`
* `--xml_file`
* `--groups` Comma separated list of data groups to load
* `--job_name` (_optional_) Used only for scheduled runs.
* `--debug` (_optional_) Toggles several debugging tools.

## Required Data XML File
`<required_data>`  
    `<group name="demo_data_set" count="6" interval="10" tolerance="2">`  
        `<ticker symbol="JPM"/>`  
    `</group>`   
`</required_data>`