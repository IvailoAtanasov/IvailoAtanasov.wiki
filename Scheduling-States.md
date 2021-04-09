## Command line scheduling  
`sudo salt 'my-minion-id' shedule.add job2name function='test.ping' when='Wednesday 2:14pm'`  

## State file scheduling
```
schedule:
  job2name:
    function: test.ping
    when: Wednesday 2:14pm
```

We can put time data in pillar
```
#/srv/pillar/times.sls
whens:
  my time: 12:00pm
  first wave: 1.00pm
  second wave: 2:00pm
```  
and than use it 
```
#state-file.sls
schedule:
  job3name:
    function: test.ping
    when: 'first wave'
  job4name:
    function: test.ping
    when: 'second wave'
```

We can use time ranges
```
schedule:
  job5name:
    range:
      start: 4:00pm
      end: 6:00pm
```

or use invert range
```
schedule:
  job5name:
    range:
      invert: True
      start: 4:00pm
      end: 6:00pm
```
We can specify exact date and time
``` 
schedule:
  job7name:
    function: pkg.install
    kwargs:
      pkgs: [{'nginx': '>1.19.3'}]
      refresh: True
    once: '2021-01-01-01-23-45'
    once_fmt: '%Y-%m-%d-%H-%M-%S'
```

Aditional arguments can be added
```
schedule:
  job2name:
    function: test.ping
    when: Wednesday 2:14pm
    job_args: 
      test: True
```

Cron notation is also supported
```
schedule:
  job9name:
    function: test.ping
    cron: '0 * * * *'
```