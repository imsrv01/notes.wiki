Welcome to the notes wiki!

NFS:

nfs-utils or nfs-common package needs to be installed on client
cat /etc/fstab
mount -t <filesystemtype> -o <remote server path> <local mount path> 
-t nfs
-o 
<remote server path> - <server>:<path>