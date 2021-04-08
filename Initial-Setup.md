# Setup Installation 

Use on of the following options
* configure repository 

  `https://repo.saltstack.com`

 *  use the bootstrap script on 

       `https://bootstrap.saltstack.com`

> ## Make sure that salt-master is >= version of salt-minions

1. ## Make sure ports 4505 and 4506 are open on the master
2. ## Installation with package manager

    `zypper in salt-master`

    `yum install salt-master`

    `apt install salt-master`

3. ## Installation with bootstrap script
    `curl -L https://bootstrap.saltstack.com -o install-salt.sh`

    `sudo sh install-salt.sh -M -P git v3000.3`
    * -M          -> master
    * -P          -> pip install
    * git v3000.3 -> git release 3000.3

4. ## Verify installation
    
     `salt --version`
5. ## List the salt finger print and store it

    `sudo salt-key -F master // this will produce master.pem and master.pub`

# Setup Minion
1. ## If salt-ssh will be used, make sure port 22 is open on minion
2. ## Installation with package manager

    `zypper in salt-minion`

    `yum install salt-minion`

    `apt install salt-minion`

3. ## Installation with bootstrap script
    `curl -L https://bootstrap.saltstack.com -o install-salt.sh`

    `sudo sh install-salt.sh -P -A 192.168.100.10 -i my-minion-id git v3000.3`
    * -P          -> pip install
    * -A  -> master ip address
    * -i -> minion id name
    * git v3000.3 -> git release 3000.3

4. ## Accept the minion key on master 
    * `sudo salt-call --local key.finger // execute on minion`
    * `sudo salt-key -f my-minion-id // execute on master and verify that fingerprint is matching`
    * `sudo salt-key -a my-minion-id // to accept the minion key `
5. ## Copy the salt master.pub key and put in
    `#/etc/salt/minion`

     `master_finger: 'master_pub_key_signature'`
6. ## Configure salt-ssh
    * Install salt-ssh with pip or package manager
    * Edit /etc/salt/roster on the salt-master with information for each system
     ``` 
      roster_defaults:
      user: daniel  
      sudo: True  
      priv: /root/.ssh/id_rsa  
      tty: True```
    * To accept the ssh key on the minion
      `salt-ssh -i `*` test.ping `