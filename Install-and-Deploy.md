##Prerequisites
* Install virtualbox
* Install vagrant
* Install vbguest plugin (for vboxsf): `vagrant plugin install vagrant-vbguest`
* Download `OwlVagrant-data.tgz`

##Installation
* clone OwlVagrant repository
* clone OwlServer repository to adjacent directory
* unpack data files from OwlVagrant-data.tgz to OwlVagrant/data
* edit hosts file, add `192.168.50.4 staging.hoxtonowl.com`

##Deploy
In the OwlVagrant directory:
* provision server with `vagrant up`
* log in to server with `vagrant ssh`

##Online Compiler
To enable online compilation on the VM, unzip `OwlProgram.online.tgz` in /opt directory on vagrant vm

