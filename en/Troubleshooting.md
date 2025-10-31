[English](Home.md) | [中文](../zh-CN/问题排查.md) | [Back to Directory](Home.md)

---

## Log Files
`log/cron.log` Task execution log

## Managing gocron with Supervisor, Exits Immediately After Startup
gocron cannot run independently, need to specify the program runtime directory, add directory in Supervisor configuration
```
directory = /path/to/gocron
```

## Reinstall
* Delete database tables
* Delete all files in conf directory
* ./gocron web

---------

* Execute `kill gocron-pid`, program does not exit
> After gocron receives SIGINT or SIGTERM signal, it will stop task scheduling and wait for running tasks to complete before exiting
