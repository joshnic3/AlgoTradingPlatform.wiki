## Manual Run
### Command Template
`python3 <repo>/tick_capture.py <parameters>`

### Staging Test Run Command
`python3 $ATP/tick_capture.py -r $DRIVE -e staging -x $DRIVE/staging/strategies/demo.xml`

### Parameters
* `--environment`
* `--root_path`
* `--xml_file`
* `--job_name` (_optional_) Used only for scheduled runs.
* `--debug` (_optional_) Toggles several debugging tools.

## Required Data
Data requirements are read from the supplied XML file.  
`<data>`  
    `<set>`  
        `<ticker symbol="JPM"/>`  
        `<ticker symbol="MS" stale_scope="2"/>`  
    `</set>`   
`</data>`