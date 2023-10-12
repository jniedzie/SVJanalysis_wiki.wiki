To ssh to the T3 without having to type your password all the time (also works for VSCode), follow the instructions below. The instructions here only work for Linux and Mac OS.

Create a public-private key pair using, press `Enter` to have an empty passphrase:
```bash
ssh-keygen -t rsa -b 4096 -f /home/$USER/.ssh/t3key
```

Copy the public key to the remote host:
```bash
ssh-copy-id <user>@t3ui01.psi.ch -i /home/$USER/.ssh/t3key
```
where you have to replace `<user>` by your T3 username.

Now try to login (replace `<user>` by your T3 username):
```bash
ssh <user>@t3ui01.psi.ch
```
You should be able to login without password!