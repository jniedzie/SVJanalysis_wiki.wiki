To ssh to the T3 without having to type your password all the time (also works for VSCode), follow the instructions below. The instructions here only work for Linux and Mac OS.

Create a public-private key pair using, press `Enter` to have an empty passphrase:
```bash
ssh-keygen -t rsa -b 4096 -f /home/$USER/.ssh/t3key
```

Copy the public key to the remote host:
```bash
ssh-copy-id -i /home/$USER/.ssh/t3key <user>@t3ui01.psi.ch
```
where you have to replace `<user>` by your T3 username.

Now try to login (replace `<user>` by your T3 username):
```bash
ssh <user>@t3ui01.psi.ch
```

Below is an example of a working execution of the above commands:    
![image](https://github.com/jniedzie/SVJanalysis_wiki/assets/69905035/5f036d32-8dce-4323-871f-61af085055f5)

You should be able to login without password!