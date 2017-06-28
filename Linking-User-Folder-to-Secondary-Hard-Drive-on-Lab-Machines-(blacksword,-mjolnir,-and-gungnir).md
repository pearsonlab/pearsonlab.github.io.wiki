The OS drive on these machines are solid state drives with limited space. As a result, folders containing large amounts of data should be stored on the secondary hard drive, mounted at `/hdd`.  The steps to create a folder in your local home directory that stores to the secondary drive are as follows:

1. Create a directory on the secondary hard drive: `sudo mkdir /hdd/<directory-name>`
1. Give yourself ownership of the folder and its files: `sudo chown -hR <username> /hdd/<directory-name>/`
1. Set permissions for the folder (the following allows read and execute for all users, but only write for the owner): `chmod 755 /hdd/<directory-name>/`
1. Create a symlink to the new directory in your preferred location, e.g.: `ln -s /hdd/<directory-name>/ /home/<username>/data`

Now whatever you store in the linked folder will be placed on the secondary hard drive!