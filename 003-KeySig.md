# Key Signature Verification
How to check which key among the multiple keys registered are used?

## Find Registered Key Signature

Actor: anadi

On: browser
* Go to https://github.com/settings/keys
* Notice multiple keys
* Notice anadi@anadi-LT key
* Its signature is f8:4c:aa:cd:a1:b8:6d:fe:4f:b2:ee:ff:a2:ea:19:25

## Check the local key

Actor: anadi

On: Laptop using terminal

```bash

$ cd ~/.ssh
$ ls *.pub
# Notice multiple .pub files: id_rsa.pub, id_ti_rsa.pub etc 
$ ssh-keygen -l -E md5 -f id_rsa.pub 
2048 MD5:f8:4c:aa:cd:a1:b8:6d:fe:4f:b2:ee:ff:a2:ea:19:25 anadi@anadi-LT (RSA)

# Note that the signature is same as in github account. Now you know what key is being used.
```


