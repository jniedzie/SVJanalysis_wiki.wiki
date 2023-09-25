Before running anything in the FW, you need to run
```bash
source setup.sh
```
You should do it after every new login.

This also activates your virtual environment, provided it's called `svj`. Else, change the name of the virtual env.

If you are new to the group or stay for a semester project, you can first use Florian's virtual environment by replacing:
```bash
__set_conda svj
```
with
```bash
__set_conda /work/fleble/anaconda3/envs/svj13
```
in `setup.sh`.