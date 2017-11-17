# Mounting the data store
- ssh in
- Make sure `/data` exists
- mount the data store
  ```
  sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 <DNS>:/ /data
  ```
  where `<DNS>` is the address of our EFS file system. (To find this, log into the AWS Console and search for "EFS" under AWS Services.
