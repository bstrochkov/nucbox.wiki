## Passwordless access
Setup access using ssh private key:  
<https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2>
## Disable ssh password authentification
After you setup passwordless access, for better security, it makes sense to disable password access completely

After you replaced the line:  
#PasswordAuthentication yes  
with the line:  
PasswordAuthentication no  
in /etc/ssh/sshd_config and you saved the file, you have to restart your ssh server using the following command in terminal:  

    sudo service ssh restart

or:  

    sudo restart ssh  

### Add user to sudoers
    
    su root
    adduser <username> sudo

### Install git
    apt install git
### Clone nucbox git project
    cd /opt
    git clone https://github.com/bstrochkov/nucbox.git