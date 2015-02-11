# Work environment

## Vagrant setup

Download Vagrant 64bit from [here](http://www.vagrantup.com/downloads)

Then install virtualbox.

    `sudo apt-get install virtualbox`

Now you have to configure vagrant. We have made almost everything by writing a Vagrantfile so that you only have to get into your development folder, move there the Vagrantfile provided by us (you can find it in the repo) and run the following command:

    `vagrant up`

Vagrant will start to configure the virtual machine. The first time you do that, it will take a little bit more of time because it has to download Ubuntu's box, it will depend on your internet connection.
After wait for this command to finish, your virtual machine will be created with all requirements that are necessary for work in this project.
The next you have to do is to run postinstall.sh script provided by vagrant. In order to do that use the following commands:

    `cd vagrantfolder/`

    `vagrant ssh`

    `sudo sh postinstall.sh`

 Congratulations! You are ready to with us work!

 But remember that this is not a GUI VM, you have to access it via SSH. The best is to take ten minutes reading [Vagrant's documentation](http://docs.vagrantup.com/v2/cli/index.html).