## Manual Run
### Command Template
`python3 <repo>/onboarding_tool.py <parameters>`

### Staging Test Run Command
`python3 $ATP/onboarding_tool.py -r $DRIVE -e staging -x <setup path>/demo.xml -f init_env,onboard_strat`

### Parameters
* `--environment`
* `--root_path`
* `--xml_file`
* `--functions` (optional) 'init_env', 'onboard_strat', 'cron_jobs'
