# Setting up Key (for 1st time):
- Get penaltykick.pem file from John.
- Copy to ~/.ssh folder in your own directory.
- chmod 400 penaltykick.pem.

Log in to Amazon Console for the lab with MFA. Navigate to EC2 > {X} Running Instances

# How to start up a computer on Amazon
- click on PK{X}
- Actions --> Instance State --> Start --> Yes, Start (this will take a few minutes to boot up)
- copy (under the Descriptions tab) the Public DNS to your clipboard.
- open a terminal on your computer (from home directory). 
```
ssh -i ~/.ssh/penaltykick.pem ubuntu@{DNS address}
```
You're in!

# Mounting Data Drive
- Amazon --> Storage --> EFS
- click on penalty kick data, then copy the "DNS name"
- go back to terminal. ls ~/data to see if this directory exists, if not make one with mkdir.
- execute the following, with changing DNR with the string saved from clipboard.
```
mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 <DNS>:/ /data
```

# Cloning Code
- cd ~/code (mkdir if not exist)
- git clone git://github.com/pearsonlab/tf_gbds.git
- git checkout to whatever branch you want

source activate tensorflow_p36

# Running Code
- Navigate to ~/code/tf_gbds
- export PYTHONPATH=$PYTHONPATH:~/code
- run whatever commands you want as you would in a normal terminal.