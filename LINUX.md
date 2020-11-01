# Introductoin 

# Compress and uncompressed files 

## TAR command

See this [useful link](https://www.tecmint.com/18-tar-command-examples-in-linux/#:~:text=The%20Linux%20%E2%80%9Ctar%E2%80%9D%20stands%20for,gzip%20and%20bzip%20in%20Linux.)  for more details 

Tar stands for : Taped archive 📦. It contains most of the necessary tools to deal with different types of archives. (tar, gz, gzip ...)

### Handy commands 

**Create an archive**

```
# tar -cvf tecmint-14-09-12.tar /home/tecmint/

/home/tecmint/
/home/tecmint/cleanfiles.sh
/home/tecmint/openvpn-2.1.4.tar.gz
/home/tecmint/tecmint-14-09-12.tar
/home/tecmint/phpmyadmin-2.11.11.3-1.el5.rf.noarch.rpm
/home/tecmint/rpmforge-release-0.5.2-2.el5.rf.i386.rpm
````

Let’s discuss each option that we have used in the above command for creating a tar archive file.

* _c_ – Creates a new .tar archive file.
* _v_ – Verbosely show the .tar file progress.
* _f_ – File name type of the archive file.
* _z_ – It's not there but if you add it it will gzip the file

**Untar file** 

To untar (unzip) a file, use _x_ (**extract**) 👐 instead of _c_ (**create**) 👶 

```
## Untar files in Current Directory ##
# tar -xvf public_html-14-09-12.tar

## Untar files in specified Directory ##
# tar -xvf public_html-14-09-12.tar -C /home/public_html/videos/

/home/public_html/videos/
/home/public_html/videos/views.php
/home/public_html/videos/index.php
/home/public_html/videos/logout.php
/home/public_html/videos/all_categories.php
/home/public_html/videos/feeds.xml
```
