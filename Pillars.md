## Organizing pillars
* location  
`/srv/pillar/`
* File organization should be same as in the state folder
```
top.sls
   - users.sls
   - pkgs.sls
   - utilities.sls
```
* Names in pillar files should be unique, otherwize will be merged in top.sls

## Retrieving Pillar Values
```
#/srv/pillar/foo.sls
single item: single value
more items:
  section 1: value 1
  section 2: value 2
a:
  b:
    c: value 3
```
```
#/srv/salt/foo.sls
{{ pillar['single item'] }}

{{ pillar['more']['section 1'] }}
{{ pillar['more']['section 2'] }}

{{ pillar['a']['b']['c'] }}
```
Or
```
{{ salt['pillar.get']('single item', 'single item default value') }}

{{ salt['pillar.get']('more:section1', 'section 1 default value') }}
{{ salt['pillar.get']('more:section2', 'section 2 default value') }}

{{ salt['pillar.get']('a:b"c', 'one more default value') }}
```
## Encrypting Pillar Values
* install gpg with package manager
* create 
  `/etc/salt/gpgkeys`  
  `chmod 0700 /etc/salt/gpgkeys`
* create gpg key pair not protected by password
* list keys
  `gpg --homedir /etc/salt/gpgkeys --list-keys`
* export the key to file
  `gpg --homedir /etc/salt/gpgkeys --armor --export <key value> > salt-pub-key.gpg` 
* use the key to encrypt data