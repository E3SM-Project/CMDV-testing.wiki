# Test workflow config
* [Example](#example)
* [Documentation](#documentation)

## Example
```yaml
cmdvVersion: v1.0
class: TestWorkflow

label: Short example workflow
doc:  |
    Simplified template for test workflow

inputs: {}    
    
outputs:
  reports:
    type: File[]
    outputSource: [deploy/report , build/report , run/report , postprocessing/report]

        
steps: 
  deploy:
    label: Default deploy step
    run: 
      baseCommand: [ 'git' , 'clone' , 'https://github.com/E3SM-Project/CMDV-testing.git']
    in: {}
    out: {}
          
  build:
    run:
      baseCommand: ['echo' , 'No build step']
    in: {}
    out: {}
    
  run:
    run:
      baseCommand: [ 'python -m unittest discover -v -s ../lib/python/  -p *_test.py' ]
    in: {}
    out: 
      report:
        type: File
        glob: run.log
        
  postprocessing:
    run: 
      baseCommand: [ 'wc' , 'run.log']
    in: {}
    out: {}
    
  archive:
    run: none
    in: {}
    out: {}    

```

## Documentation
### Workflow 

Field | Type  | Description | Values 
--- | --- | --- | ---
**cmdvVersion** | string |  Version of document syntax | v1.0
**class** | string | Specifies document type | Test-Workflow
label | string | Short document label | 
doc | string | Human readable description of test workflow |
inputs | [Input](#input) | Specifies workflow input, e.g. repository if not local | |
outputs | [Output](#output) | Specifies workflow output | |
**steps** | map<Step.name,[Step](#step)> | Workflow steps, step names and order can be configured in system config. | Default step names are deploy, build , run , postprocessing , archive | 

### Input (alpha)

Required input for workflow, if input is a file the system will check if file is accessible otherwise the test will fail.

### Output (alpha)

Expected output files to be captured and returned after executing the workflow. Files will be placed in the current working directory.



### Step

Field | Type  | Description | Values 
--- | --- | --- | ---
name | string | Step name, default value from key in [steps](#workflow) |
label | string | Short description of step |
**run** | string or CommandLineTool | run command , if CommandLineTool at minimum baseCommand is required |
in | map<StepInput.name,[StepInput](#stepinput) | |
out | map<StepOutput.name,[StepOutput](#stepinput) | |

```yaml
    label: Default deploy step
    run: 
      baseCommand: []
    in: 
      repo:
        type: Directory
        location: URI #
      destination: 
        valueFrom: ${inputs.directories.deploy}
        default: ${config.base}   
    out:
      - report:
          type: File
          glob: deploy.log
      - dir: 
          type: Directory
          glob: none
```

### StepInput

### StepOutput

## Template for config

```yaml
cmdvVersion: v1.0
class: Test-Workflow

label: Test-Config
doc:  |
    Template for test config

inputs:
  repo:
    location: none
  directories : 
    deploy : null
    build  : null
    run    : null
    postprocessing : null  
    data   : null  
     
    
outputs:
  reports:
    type: File[]
    outputSource: [deploy/report , build/report , run/report , postprocessing/report]

        
steps: 
  deploy:
    label: Default deploy step
    run: 
      baseCommand: []
    in: 
      repo:
        type: Directory
        location: URI #
      destination: 
        valueFrom: ${inputs.directories.deploy}
        default: ${config.base}   
    out:
      - report:
          type: File
          glob: deploy.log
      - dir: 
          type: Directory
          glob: none
          
  build:
    run:
      baseCommand: [ 'make' ]
    in: {}
    out: 
      - report:
        type: File
        glob: build.log
      - dir: 
        type: Directory
        glob: none
      - binary: 
        type: File[]
        glob: "*local-test"  # name of executable
    
  run:
    run:
      baseCommand: [ 'mam_box_test' ]
    in: {}
    out: 
      - report:
        type: File
        glob: "run.log"
      - dir:
        type: Directory?
        glob: none
        
  postprocessing:
    run: # workflow or tool or baseCommand
      baseCommand: [ 'echo "Done"']
    in: {}
    out: {}
    
  archive:
    run: none
    in: {}
    out: {}    




requirements:
  - class: CMDV-Config
    include:
      name: config
      glob: global_test_config.json
      class: CMDVGlobalConfig
      
  - class: SchemaDefRequirement
    types:
      - type: enum
        name: repo_types
        label: Repo types
        symbols:
          - git
          - local
      - type: record
        label: Repository type
        name: Repository
        fields:
          - name: location
            type: URI
            doc: |
              This may be a relative reference, in which case it must be resolved using the base IRI
              of the document.
          - name: type
            label: whole numbers
            doc: Type of repository
            type: repo_types
```

# End

### End 2