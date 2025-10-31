[English](Home.md) | [中文](../zh-CN/定时任务.md) | [Back to Directory](Home.md)

---

### Crontab Time Expression
> Linux-crontab time expression syntax, supports second-level task definition   
Format: second minute hour day month week    
Examples:   
1 * * * * * Run at the first second of every minute   
*/20 * * * * * Run every 20 seconds   
0 30 21 * * * Run once every day at 21:30:00    
0 0 23 * * 6 Run once every Saturday at 23:00:00   
Shortcut syntax:   
@yearly Run once a year   
@monthly Run once a month   
@weekly Run once a week   
@daily Run once a day   
@midnight Run once at midnight every day   
@hourly Run once an hour   
@every 30s Run every 30 seconds    
@every 1m20s Run every 1 minute and 20 seconds    
@every 3h5m10s Run every 3 hours, 5 minutes and 10 seconds    

### Execution Method
* shell: Execute shell commands on remote host 
* HTTP: Execute HTTP-GET request 

### Command
> Enter the corresponding command according to the selected execution method
* shell
  * `ps aux | grep gocron`
* HTTP 
  * URL address https://golang.org

### Task Timeout
> Task execution timeout, forced termination, default 0, no limit   
Shell task execution time cannot exceed 86400 seconds                
HTTP task execution time cannot exceed 300 seconds.  


### Task Retry Count on Failure
> Unable to connect to remote host, shell returns non-zero value, HTTP response code is not 200, etc.    
Can execute the task again, retry interval = retry count * 1 minute       
Retry at intervals of 1 minute, 2 minutes, 3 minutes... Range 1-10      
Example: Retry count is `2`     
Task execution failed, sleep 1 minute, execute task again   
Execution failed again, sleep 2 minutes, execute task again          
Default 0, no retry.   

### Single Instance Run
> If the previous task has not been completed, the next task will not be executed, and the task log status is canceled.
