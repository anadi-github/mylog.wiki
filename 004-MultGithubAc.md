# Using Multiple Github accounts on one Linux Account

Using [this tutorial](https://www.freecodecamp.org/news/manage-multiple-github-accounts-the-ssh-way-2dadc30ccaca/) to set up local repos for anadi (am) and anadi-github (ag) on single laptop.

* On anadi-LT ~/.ssh/id_rsa already exists for anadi. 
* Create key for anadi-github:

```bash
$ ssh-keygen -t rsa -C "anadi.github@gmail.com"
Generating public/private rsa key pair.
Enter file in which to save the key (/home/anadi/.ssh/id_rsa): id_rsa_ag
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in id_rsa_ag.
Your public key has been saved in id_rsa_ag.pub.
The key fingerprint is:
SHA256:OTiUCYwnMs2cX51NvxEsQnlQ0MbkH8yrzN5X4uPKryA anadi.github@gmail.com
The key's randomart image is:
+---[RSA 2048]----+
| + +.  o+%+..    |
|o B o..o=.B+..   |
| o + .+  +..*    |
|    .. . . . =   |
|      o S   +    |
|       . + .  . .|
|        E =  . o |
|         o +  +  |
|          . =*o. |
+----[SHA256]-----+

```

* Register id_rsa_ag with anadi-github account
* Set the content of ~/.ssh/config to this:
```

#Default Github
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa

#anadi-github
Host github.com-ag
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa_ag

#anadi-teemup
Host github.com-at
	HostName github.com
	User git
	IdentityFile ~/.ssh/id_rsa_at

```

* Go to am dir and clone the project:
```bash
anadi@anadi-LT:~/wkspcMulti/am
$ git clone git@github.com:anadi-github/mylog.git
$ git config user.name
anadi
$ git config user.email 
mishra.anadi@gmail.com
```

* Go to ag dir and clone the project (Note github.com-ag, used from config file):
```bash
anadi@anadi-LT:~/wkspcMulti/ag
$ git clone git@github.com-ag:anadi-github/mylog.git
Cloning into 'mylog'...
$ git config user.name "anadi-github"
$ git config user.email "anadi.github@gmail.com"
```

* Do similar for anadi-teemup by modifying github.com to github.com-at in repo path

