# Organize top.sls

* Make the state files modular. Each file must do one thing and do it very well
    ```
    /srv/salt/mysql/files/
    /srv/salt/mysql/client.sls
    /srv/salt/mysql/map.jinja
    /srv/salt/mysql/python.sls
    /srv/salt/mysql/server.sls
    ```
* Organize the top.sls to define state for each kind of servers  
    ```
    #/srv/salt/top.sls
    base:
       '*':
         - apache
    dev:
       'os:Debian':
         - match: grain
         - vim
    test:
       '* and not G@os: Debian':
         - match: compound
         - emacs
     ```    
     or   
     ```
    base:
       '*'
         - firewall
         - user.accounts
       'dev*':
         - dev.devtools
       '*db'
         - db.dataaseconfig
       '*web*':
         - web.webserver
     ```
> Note the "- match" specify pattern for matching. For example compound, or grains, or nodegroup