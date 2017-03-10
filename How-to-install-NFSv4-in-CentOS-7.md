# Here I install nfs version 4, known as NFSv4 

# WHAT IS NFS?
## Network File System (NFS) is a protocol that allows sharing file systems over the network, known as a distributed filesystem.
That is means that we can store files to a directory on a remote server and clients can mount the share.
The remote directory will appear to the client as if it were local,although all data saved to it resides on the server.

## WHY NFSv4?
FROM https://www.centos.org/docs/5/html/Deployment_Guide-en-US/ch-nfs.html#s1-nfs-how
###Currently, there are three versions of NFS:
* NFS version 2 (NFSv2) is older and is widely supported. 
* NFS version 3 (NFSv3) has more features, including 64bit file handles, Safe Async writes and more robust error handling. 
* NFS version 4 (NFSv4) works through firewalls and on the Internet, no longer requires portmapper, supports ACLs, and utilizes stateful operations.


***
BEGIN SCRIPT

***

> YOU MUST BE ROOT TO EXECUTE - sudo su

1.  Install the appropriate packages

     * nfs-utils contains the userspace server and client tools necessary to use the kernel's NFS abilities. 
     * libnfsidmap is a library holding mulitiple methods of mapping names to id's and visa versa, mainly for NFSv4.

`yum -y install nfs-utils libnfsidmap`

2. Create a globally accessible directory which will serve as the root of the file share

    * 2a. Create subdirectories for each stage of the deployment cycle - development and testing:
    * 2b. Create subdirectory for home directories
    * 2c. Change permissions to wide open for the top directory and its subdirectories (regressively change permission)

`mkdir /var/nfsshare `

`mkdir /var/nfsshare/devstage`

`mkdir /var/nfsshare/testingstage`

`mkdir /var/nfsshare/home_dirs`

`chmod -R 777 /var/nfsshare/`

> ALTERNATIVE APPROACH:
> If you don't want to make subdirectories, use this instead of the scripts below: mkdir -m 777 /var/nfsshare


3. Open /etc/exports 

   * /etc/exports is the configuration file that manages which filesystems are exported and how.
   * Add an entry that identifies the directory we want to export by NFS
    followed by which clients they are exported to and the options that govern how the export will be trea#ted
   * Use the internal ip address of the client to which you are exporti#ng.
   * When done, save and close the file:

`cd /var/nfsshare/`

`echo "/var/nfsshare/home_dirs XX.XXX.X.X/8(rw,sync,no_all_squash)
/var/nfsshare/devstage  XX.XXX.X.X/8(rw,sync,no_all_squash)
/var/nfsshare/testingstage  XX.XXX.X.X/8(rw,sync,no_all_squash)" >> /etc/exports
`
WATCH OUT:

* The exports file is very picky. 
* Make sure there's no space between the network and the parenthesized options as well as no spaces around the commas that separate the options.

EXPLANATION:

* We make the share available to  XX.XXX.X.X/8 in 
* The rw++ option allows both read and write access to the share. 
* sync flushes any changes to a file immediately to disk.
* While writing to disk might make access to the file slower at times,
* the delay won't be noticeable unless your system is under high load, and it would seem like a fair trade-off for the safety that immediate flushes provide in the event of a crash.
NOTE:
* NFS will effectively squash the root user's ownership when root_squash is provided by changing the owner to nfsnobody. 
* This is a security measure that mitigates the risk of a root user on the client system attempting to write a file to the share with root ownership (otherwise a malicious user could store a file and mark it executable where it might be run with root privileges). 
* If you want to squash the ownership of all files to nfsnobdy, you can use the all_squash option.
ALTERNATIVE APPROACH:
* If only have one directory (no subdirectories for development cycle - dev, testing), use this script:

  `cd /var/nfsshare/`

  `echo "/var/nfsshare XX.XXX.XX.X/8(rw,sync,root_squash)" >> /etc/exports`

4. Start the necessary services and register them so that they will start when the server boots:

* The rpcbind server converts RPC program numbers into universal addresses.
* nfs-server starts the NFS server and the appropriate RPC processes to service requests for shared NFS file systems. It enables the clients to access NFS shares.
* nfs-lock is a mandatory service that starts the appropriate RPC processes to allow NFS clients to lock files on the server.
* nfs-idmap translates user and group ids into names

`systemctl enable rcpbind`

`systemctl enable nfs-server `

`systemctl enable nfs-lock `

`systemctl enable nfs-idmap `

`systemctl start rpcbind`

`systemctl start nfs-server`

`systemctl start nfs-lock`

`systemctl start nfs-idmap`


5. Open ports 111, 2048, and 2049 in the firewall to allow traffic through:
* port 111 is protocol Portmapper // Transport: TCP/IP
* port 2048 is protocol	dls-monitor  // Transport: 
* port 2049 is protocol	NFS, WebNFS // Transport: TCP, UDP

`firewall-cmd --permanent --zone public --add-service rpc-bind`

`firewall-cmd --permanent --zone public --add-service mountd`

`firewall-cmd --permanent --zone public --add-service nfs`

`firewall-cmd --reload`

`systemctl restart nfs-server`

EXPLANATION:
* NFS relies on a few other services, which is why we also enabled rpcbind and opened firewall ports for rpcbind and mountd. 
* NFS works on top of the Remote Procedure Call (RPC) protocol, and rcpind is responsible for mapping the RPC-based services to their ports. 
* An incoming connection from a client first hits the rpcbind service, providing an RPC identifier. 
* Rpcbind resolves the identifier to a particular service (NFS in this case) and redirects the client to the appropriate port. 
* There, mountd handles the request to determine whether the requested share is exported and whether the client is allowed to access it.

5a. PREP TO INSTALL NFS SHARE ON CLIENT
* install net tools to get ifconfig
* use ifconfig to find your IP address, you will use this for the client.

`yum -y install net-tools`

`ifconfig`