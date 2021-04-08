## Target minions
* Globs  
  * Match all minions:  
  `salt '*' test.version`  
  * Match all minions in the example.net domain or any of the example domains:  
  `salt '*.example.net' test.version`  
  * Match the web1 through web5 minions:  
  `salt 'web[1-5]' test.version`  
  * Match the web1 and web3 minions:  
  `salt 'web[1,3]' test.version`  
  * Match the web-x, web-y, and web-z minions:  
  `salt 'web-[x-z]' test.version`  
* Regex  
  `salt -E 'web1-(prod|devel)' test.version`
* Lists  
  * inline list  
  `salt -L 'web1,web2,web3' test.version`  
  * file list  
  `salt -L $(< minion-list.txt) test.ping`
* Grains  
  * Simple grains  
  `salt -G 'os:Fedora' test.version`  
  * Grains with glob  
  `salt -G 'ec2_tags:environment:*production*'`
* Pillars  
  * Simple pillars  
  `salt -I 'somekey:specialvalue' test.version`
  * Pillar with globs  
  `salt -I 'foo:bar:baz*' test.version`
* IP ranges  
  `salt -S 192.168.40.20 test.version`
* Compound  
  Letter Match Type ------ Example  
  G ---- Grain glob ------ G@os:Ubuntu  
  E ---- PCRE Minion ID -- E@web\d+\.(dev|qa|prod)\.loc  
  P ---- Grains PCRE ----- P@os:(RedHat|Fedora|CentOS)  
  L ---- List of minions - L@minion1.example.com,minion3.domain.com or bl*.domain.com  
  I ---- Pillar glob ----- I@pdata:foobar  
  J ---- Pillar PCRE ----- J@pdata:^(foo|bar)$  
  S ---- Subnet/IP addr -- S@192.168.1.0/24 or S@192.168.1.100  
  R ---- Range Cluster --- R@%foo.bar  
  N ---- Nodegroup ------- N@group1
     
  `salt -C 'G@os:Debian and webser* or E@db.*' test.version`  
  `salt -C '( ms-1 or G@id:ms-3 ) and G@id:ms-3' test.version`  
  `salt -C 'J|@foo|bar|^foo:bar$ or J!@gitrepo!https://github.com:example/project.git' test.ping`  