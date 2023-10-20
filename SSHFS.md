You can use SSHFS to navigate through you files on the T3 you can use `sshfs`.     
First install `sshfs` (this depends on your OS):
* For Linux: `sudo apt-get install sshfs`
* For MacOS: ...    

Then create a folder somewhere on your laptop where you want to access the T3, e.g.:
```bash
mkdir ~/t3work
```
And then mount the T3 `/work` folder in this folder (replace `<username>` by your T3 username):
```bash
sudo sshfs -o allow_other <username>@t3ui01.psi.ch:/work/<username>/ ~/t3work
```
You can mount any folder

Now you can open the folder on `~/t3work` directly on your laptop (using your usual file explorer, e.g. Finder on MacOS).
