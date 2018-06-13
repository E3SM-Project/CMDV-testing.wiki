
Config template:

```yaml
cmdvVersion: v1.0
class: CMDVGlobalConfig

label: Global-Config
doc:  |
    Template for global config
    

hints:
  cime: {}
  git: {}
  docker: {}

repo:
  path: ./ # e.g http://... | file://.... | ./tmp , default path of config file
  type: local # e.g git|local|...  , default local


tests:
  suffix: verification.test.yaml # suffix for test config file, default test.json

session:
  prefix: null   # prefix for session dir
  path: /tmp/testing/cmdv/
  
dashboard:
  path: URI
  type: enum # e.g cdash| cmdv-testing |...  , default local 
  
archive:
  path: URI
  type: enum # e.g cdash| cmdv-testing |...  , default local
  
workflow:
  steps: ["deploy" , "build" , "run" , "postprocessing"]
  
custom: {}       
```

Field | Type | Description
--- | --- | ---
cmdvVersion | v1.0 | Version of document syntax

