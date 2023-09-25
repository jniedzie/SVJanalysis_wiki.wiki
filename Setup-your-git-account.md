Before you install the FW, you need to set up your git account.
```bash
git config --global user.name '<your name> <your last name>'
git config --global user.email '<your e-mail>'
git config --global user.github <your github username>
```

Replace <X> by what corresponds for you (without the \<\>).

To check that the config is correct, do:
```bash
git config --list
```

We recommend that you setup an SSH key for cloning / pushing / pulling.   
See instructions [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to generate a new key and [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to add the key to your account. **Warning: if you have a MacOS laptop, you will automatically be given MacOS instructions, but the remote machines on the T3 are Linux machines, so you should follow Linux instructions.**   
You can test that everything went fine by following instructions [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection).