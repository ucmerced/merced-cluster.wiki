You can use either "sftp" or "scp" commands on Linux or MacOS, which are quite similar. Windows users, please see below. If you have a large number of small files to transfer, it will be faster if you first create an archive out of the files with "tar". These commands should be run from your local machine.

**Transfer files to the Cluster**
```
$ scp [from] [to]
$ sftp [from] [to]
```

Example (one file):
```
$ scp   /path/coolFile.txt   YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid
# OR
$ sftp   /path/coolFile.txt   YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid
```
Example (directory with files):
```
$ scp   -r   -p /path/coolDirectory YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid
# OR
$ sftp   -r   -p /path/coolDirectory YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid
```

'-r' option means that recursive copy and '-p' option preserves the permissions of the files.

**Transfer files from the Cluster**

Example (one file):
```
$ scp  YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid /path/coolFile.txt
# OR
$ sftp  YOURUCMERCEDNETID@merced.ucmerced.edu:/home/fas/admins/coolKid /path/coolFile.txt
```
**Transferring files in Windows Operating Systems**

Go to the link https://winscp.net/eng/download.php and download WinSCP. 
Installation instructions are on here,  https://winscp.net/eng/docs/guide_install. 
WinSCP can cooperate with PuTTY/MobaXterm software.

**Third Party sftp client**

You can use [FileZilla](https://filezilla-project.org/) (Linux and Windows) or [Cyberduck](https://filezilla-project.org/) (MacOS and Windows) to transfer files as easy as drag and drop!