## Manual Run
### Command Template
`python3 <repo>/data_loader.py <parameters>`

### Staging Test Run Command
`python3 $ATP/data_loader.py -e staging -r $DRIVE -x $DRIVE/staging/strategies/demo.xml -j test_run`

### Parameters
* `--environment`
* `--root_path`
* `--xml_file`
* `--job_name` (_optional_) Used only for scheduled runs.
* `--debug` (_optional_) Toggles several debugging tools.

## Required Data
Data requirements are read from the supplied XML file.  
`<data>`  
    `<twap name="DEMO_TWAPS" count="6" interval="10" tolerance="2">`  
        `<ticker symbol="JPM"/>`  
        `<ticker symbol="NMR"/>`  
        `<ticker symbol="MS"/>`  
    `</twap>`   
`</data>`