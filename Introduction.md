## Local development cycle


![from local debugging to automated testing](Images/dev-cycle.png)


## cmdv-test-runner

On execution the test-runner tries
1. Find test-runner config

   If the test-runner is called without ***--config*** option then the runner tries to find a file called ***cmdv-testing.config.yaml*** in the current directory or all sub-directories. If the config is not found it will try to find it in all parent directories untill a parent conatins a ***.git*** subdirectory or the root dir is reached.

   ![](Images/search-config.png)   

2. Identify test workflows
3. Initialize testing session
4. Execute individual test workflows  
