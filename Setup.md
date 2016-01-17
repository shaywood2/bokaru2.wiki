1. Install VirtualBox

2. Install Vagrant

3. Fork the Git repository

4. Clone your fork to a directory on your computer

5. Open a console window on your computer.

6. Navigate to the directory where you cloned the Git repository.

7. Run the command:

     `vagrant up`

8. Once the vagrant provisioning is complete you can access your VM with this command:

     `vagrant ssh`

9. Follow these steps to bind the python command to version 3 of python:

a. Open ~/.bashrc

b. Add an alias like: 
    `alias python=python3`

c. Save the file

d. Restart your console window.

10. Install pip3:

     `sudo apt-get install python3-pip`

11. Install Django version 1.9

     `sudo pip3 install Django`


