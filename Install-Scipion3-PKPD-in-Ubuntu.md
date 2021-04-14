# Install from a fresh Ubuntu installation

1. Install [Miniconda](https://docs.conda.io/en/latest/miniconda.html#linux-installers)
1. Install Scipion3 without Xmipp

```
sudo apt-get install gcc git
conda activate
cd
pip install --user scipion-installer
python -m scipioninstaller scipion3 -j 4 -noXmipp
git clone --branch python3_migration https://github.com/cossorzano/scipion-pkpd.git
~/scipion3/scipion3 installp -p /home/user/scipion-pkpd --devel
```
1. Install scipion-pkpd in its development branch
```
git clone --branch python3_migration https://github.com/cossorzano/scipion-pkpd.git
~/scipion3/scipion3 installp -p /home/user/scipion-pkpd --devel
```
It may give a couple of error messages, to test if it is installed do
```
~/scipion3/scipion3 python 
import pkpd
CTRL-D
```

