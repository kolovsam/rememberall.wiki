After downloading and installing Vagrant...

1. Create a folder using `mkdir` and move into this folder.
2. `vagrant init`
3. `vagrant box add --name<url>`
4. Should you run into the problem where you must upgrade VirtualBox
```
sudo apt-get purge virtualbox-x.x
download next version
sudo dpkg -i
```
5. Fire up your vagrant machine: `vagrant up`
6. Open a command line in your virtual machine: `vagrant ssh`