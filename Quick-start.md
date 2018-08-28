


## Prerequistits:
- A repository with existing config files 

## Steps
```bash
git clone --recursive git@github.com:E3SM-Project/CMDV-testing.git
cd CMDV-testing
source init.sh
git clone git@github.com:{ORGANIZATION}/{REPOSITORY}
cmdv-test-runner --config {REPOSITORY}/cmdv-testing.config.yaml
```

1. Install from github
    
    ```git clone --recursive git@github.com:E3SM-Project/CMDV-testing.git```

2. Setup environment
    ```
    cd CMDV-testing
    source init.sh
    ```     