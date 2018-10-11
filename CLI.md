# Command line interface



Commad line options

Option | Values | Description 
--- | --- | ---
-d --dir | - | - 
--cmdv --config | *path to cmdv-test-runner config file* | default config file name is cmdv-testing.config.yaml, if no config is specified the test runner will try to find a file with this name within the git repo boundaries
--test | *path to test workflow* | can be added multiple times, if option is not given tests will be auto discovered (see test section in cmdv-test-runner config)
--print-config | - | initialize config from file and print config



 

List all options:

```bash
cmdv-test-runner --help

usage: cmdv-test-runner [-h] [--cmdv CONFIG] [--test TEST] [--format FORMAT]
                        [-c CLONE] [-b BRANCH] [-global-config DEFAULTS]
                        [--archive ARCHIVE] [-s {all,deploy,build,run,post}]
                        [-d DIR] [--deploy DEPLOY] [--project REPO] [--clean]
                        [--print-config] [--debug] [-v]

optional arguments:
  -h, --help            show this help message and exit
  --cmdv CONFIG, --config CONFIG
                        config file (json)
  --test TEST           test config(json)
  --format FORMAT       yaml | json
  -c CLONE, --clone CLONE
                        git clone path
  -b BRANCH, --branch BRANCH
                        increase output verbosity
  -global-config DEFAULTS, --defaults DEFAULTS
                        global config file (json)
  --archive ARCHIVE     enable archiving
  -s {all,deploy,build,run,post}, --step {all,deploy,build,run,post}
                        config file (json)
  -d DIR, --dir DIR     base directory for session and test directories,
                        default is current working directoy
  --deploy DEPLOY       deploy directory , if -d is provided copies data from
                        working dir into deploy dir. Overwrites deployment
                        path in config
  --project REPO, --repo REPO
                        project/repo/test directory, contains test code; used
                        to discover tests. Default current directory
  --clean               start with fresh working directory
  --print-config        print config and exit
  --debug               debug level, multiple calls increase the level
  ```


