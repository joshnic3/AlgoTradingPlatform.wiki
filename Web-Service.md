## Manual Run
### Command Template
`python3 <repo>/web_service.py <parameters>`

### Staging Run
In the shell:   
`ps -fA | grep python`.   
`kill -9 <web service pid>`

then run the web service:     
`python3 $ATP/web_service.py -e staging -r $DRIVE &`

### Parameters
* `--environment`
* `--root_path`
