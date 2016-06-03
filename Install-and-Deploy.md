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

If the local hosts file is configured correctly you should now be able to hit the server on http://staging.hoxtonowl.com

Editing html, php and js files in the local `OwlServer` repository should reflect immediately, as the relevant directories are symlinked from inside the VM.

* log in to server with `vagrant ssh`

Useful for admin and stopping/starting services

##Online Compiler
To enable online compilation on the VM, unzip `OwlProgram.online.tgz` in /opt directory on vagrant vm

