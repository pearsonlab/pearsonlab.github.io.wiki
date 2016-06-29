# Access to Server using SSH

------

1. On client, generate rsa key and add to ssh-agent

* There are several ways to generate an rsa key pair.

  * The GitHub way:

    * Create a new ssh key, using the provided email as a label
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
Generating public/private rsa key pair.
```
    * When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

    * At the "Enter passphrase (empty for no passphrase)" prompt, type a secure passphrase. A passphrase is a long word to identify your rsa key. It is okay to leave it blank and hit Enter.

    * Before adding a new SSH key to the ssh-agent, you should have checked for existing SSH keys and generated a new SSH key. 
```
# start the ssh-agent in the background
eval "$(ssh-agent -s)"
```

    * Add your SSH key to the ssh-agent.
```
ssh-add ~/.ssh/id_rsa
```

2. On Server, change user authorization

* Go to Terminal:
```
    cd /etc/ssh/
    sudo vim sshd_config
```

* On Line 90, add user to Allowusers

* Restart ssh to make changes valid
```
    sudo service sshd restart
```

* Now proceed with your client machine to connect to server via SSH!
