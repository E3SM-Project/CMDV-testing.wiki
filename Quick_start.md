Setup cmdv-test-runner

Prerequistits:
- A repository with existing config files 


1. `git clone --recursive git@github.com:E3SM-Project/CMDV-testing.git`
2. `source CMDV-testing/init.sh`
3. `git clone git@github.com:{ORGANIZATION}/{REPOSITORY}`
4. `cmdv-test-runner --config {REPOSITORY}/cmdv-testing.config.yaml`