# Install from a fresh Ubuntu installation

1. Install [Miniconda](https://docs.conda.io/en/latest/miniconda.html#linux-installers)
1. Install scipion3 without Xmipp

```
sudo apt-get install gcc
conda activate
pip install --user scipion-installer
python -m scipioninstaller /home/user/scipion3 -j 4 -noXmipp
```

