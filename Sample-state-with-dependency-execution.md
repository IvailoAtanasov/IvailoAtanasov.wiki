```
# example-webserver.sls  
example-webserver:
  pkg.installed:
    - name: apache2
  service.running:
    - require:
      - firewall
      - webserver-files
      - webserver-ssl

```