You can use either "sftp" or "ssh" commands on Linux or MacOS which are quite similar. If you have a large number of small files to transfer, it will be faster if you first create an archive out of the files with "tar".

**Transfer files to the Cluster**
```
$ sftp [from] [to]
```

Example (one file):
```
sftp   /path/coolFile.txt   YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid
```
Example (directory with files):
```
sftp   -r   -p /path/coolDirectory YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid
```

'-r' option means that recursive copy and '-p' option preserves the permissions of the files.

**Transfer files from the Cluster**

Example (one file):
```
sftp  YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid /path/coolFile.txt
```
**Transferring files in Windows Operating Systems**

Go to the link https://winscp.net/eng/download.php and download WinSCP. 
Installation instructions are on here,  https://winscp.net/eng/docs/guide_install. 
WinSCP can cooperate with PuTTY/MobaXterm software.

**Third Party sftp client**

You can use [FileZilla](https://filezilla-project.org/) (Linux and Windows) or [Cyberduck](https://filezilla-project.org/) (MacOS and Windows) to transfer files as easy as drag and drop!