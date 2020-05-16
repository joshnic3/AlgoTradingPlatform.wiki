## Useful Links
* Kanban Board: [Trello](https://trello.com/b/lTtLN1Sj)
* Database schema: [DBDiagram.io](https://dbdiagram.io/d/5ea46bf539d18f5553fe338f)

## Branches
* Master: master
* Production: production (rebased from Master)
* Staging: staging (rebased from Master)
* Current development branch: _release version_._sub-release version_._sprint number_
    <br>e.g. 0.1.3
* Feature branch: _release version_._sub-release version_._sprint number_-_feature name_
    <br>e.g. 0.1.3-web_service_update_risk_profile

## Setup Development Environment
1. Clone and pull latest versions of the repo.
2. Use pip3 to install requests and sqlite3
3. Set up environment variables:   
    i. `sudo nano /etc/profile`    
    ii. Add the following rows:   
        - $ATP = _repo path_  
        - $DRIVE = _drive path_  
2. Run the [on boarding tool](https://github.com/joshnic3/AlgoTradingPlatform/wiki/On-boarding-Tool#staging-test-run-command)
3. Copy data loader configuration files into _$DRIVE/dev/configs_
4. Setup Alpaca dev account
    1. Create an account [here](https://app.alpaca.markets/signup)
    2. Copy and paste API key and secret key into _$DRIVE/dev/configs/algo_trading_platform_configs.json_