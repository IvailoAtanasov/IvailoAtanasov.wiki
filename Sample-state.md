```
# example-webserver.sls using dependencies  
example-webserver:
  pkg.installed:
    - name: apache2
  service.running:
    - require:
      - firewall
      - webserver-files
      - webserver-ssl

```