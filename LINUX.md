# TOC

- [Compress and uncompressed files](#compress-and-uncompressed-files)
  * [TAR command](#tar-command)
    + [Handy commands](#handy-commands)
- [Wget vs curl](#wget-vs-curl)
- [Apt command](#apt-command)
- [Linux directories explained](#linux-directories-explained)
- [Analyze command performances](#analyze-command-performances)
- [Find the current directory name inside a bash script](#find-the-current-directory-name-inside-a-bash-script)
- [Bash scripting and notes](#bash-scripting-and-notes)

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


# Wget vs curl 

The main differences are:

* wget's major strong side compared to curl is its ability to download recursively.
* wget is command line only. There's no lib or anything, but curl's features are powered by libcurl.
* curl supports FTP, FTPS, HTTP, HTTPS, SCP, SFTP, TFTP, TELNET, DICT, LDAP, LDAPS, FILE, POP3, IMAP, SMTP, RTMP and RTSP. wget supports HTTP, HTTPS and FTP.
* curl builds and runs on more platforms than wget.
* wget is released under a free software copyleft license (the GNU GPL). curl is released under a free software permissive license (a MIT derivate).
* curl offers upload and sending capabilities. wget only offers plain HTTP POST support.
* You can see more details at the following link: [Curl vs wGet](https://daniel.haxx.se/docs/curl-vs-wget.html)

# Apt command

* Stands for advanced package management tool. 
* It helps you manage the packages (Softwares) under Debian and Ubuntu distribution. 
* Thanks to apt, you get install, list, uninstall, upgrade...easily your packages (softwares)
* You can find all the useful options related to this command here :  https://linuxize.com/post/how-to-use-apt-command/
https://www.youtube.com/watch?v=X20QCZlOhzM

# Linux directories explained

https://www.youtube.com/watch?v=X20QCZlOhzM  
https://www.youtube.com/watch?v=42iQKuQodW4

![Linux directory structure](https://www.tecmint.com/wp-content/uploads/2013/09/Linux-Directory-Structure.jpeg)

No need to remembers all of the folders, just remember the following : 
* bin : where binaries are stored like (ls, cd, ...). You can find where each binary is stored by typing `which command`
* sbin : system binaries that should only be used by the admin (like mount...)
* root : the home directory for the root 
* usr : multi-user directory. Where custom binaries are stored
* home : You will find your personal folder (home/you) in this directory 
* dev : contains files related to mounted devices 
* etc : contains the configuration files 

# Analyze command performances 

You can use [hyperfine](https://github.com/sharkdp/hyperfine) by running for example 

```
$ git rev-parse HEAD >tip
$ hyperfine --warmup=3 \
  'git cat-file --batch <tip' \
  'git cat-file --batch-check="%(objectsize:disk)" <tip'
```

# Find the current directory name inside a bash script 

You can use the `dirname `command which outputs the directory of the file provided as the first argument to the command.  
`$0` referes to the file in which the bash is executed 

For more information, go to the following links : [Find the current directory](https://stackoverflow.com/questions/242538/unix-shell-script-find-out-which-directory-the-script-file-resides)   [dirname command in depth](https://en.wikipedia.org/wiki/Dirname)  [Meaning of $0](https://unix.stackexchange.com/questions/280454/what-is-the-meaning-of-0-in-the-bash-shell#:~:text=%240%20Expands%20to%20the%20name,the%20name%20of%20that%20file.)

```
BASEDIR=$(dirname "$0")
echo "$BASEDIR"
```

# Bash scripting and notes 

You can find all the important commands in the following link [Bach command cheatsheet](https://devhints.io/bash#conditionals)

Here are some side notes : 

## Difference between [ and [[ conditionals

`if [ condition ]`

[ is another name for the traditional test command. [ / test is a standard POSIX utility. All POSIX shells have it builtin (though that's not required by POSIX²). The test command sets an exit code and the if statement acts accordingly. Typical tests are whether a file exists or one number is equal to another.

`if [[ condition ]]`

This is a new upgraded variation on test¹ from ksh that bash, zsh, yash, busybox sh also support. This [[ ... ]] construct also sets an exit code and the if statement acts accordingly. Among its extended features, it can test whether a string matches a wildcard pattern (not in busybox sh).

## A nice way to ask for inputs 

```
    while [ "x$USER_CONSOLE" = "x" ] 
    do
        echo Veuillez renseigner l utilisateur CONSOLE: && read USER_CONSOLE
    done
```

## set -e 

set -e will make the bash script stops whenever there is an error. 

set -e stops the execution of a script if a command or pipeline has an error - which is the opposite of the default shell behaviour, which is to ignore errors in scripts. Type help set in a terminal to see the documentation for this built-in command.