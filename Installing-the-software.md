Installing MetaCarvel is very easy. To install and run MetaCarvel, you will need [Samtools](http://samtools.sourceforge.net), [Bedtools](http://bedtools.readthedocs.io/en/latest/), [Networkx](https://networkx.github.io/)(Version < 1.11). 
You can install Networkx as described [here](https://pypi.org/project/networkx/1.10/).
Briefly, you need to run following:
```
pip install networkx==1.10
```
If this doesn't work, you can download the source from [here](https://files.pythonhosted.org/packages/cb/fc/9b1c805b9abe249b9ce786d2ac9e6808d7776237d195365d50188a38dc30/networkx-1.10.tar.gz) and install from source.

We use Open Graph Drawing Library (OGDF) in our code, but we are distributing that code with MetaCarvel since newer versions of OGDF library have different architecture and it can be hard to install MetaCarvel while setting all the paths correctly.

To install MetaCarvel, you simply need to run
```
git clone --recursive  https://github.com/marbl/MetaCarvel.git
bash install.sh
```
This would first install OGDF library and then compile MetaCarvel code. And that's it! You are ready to run MetaCarvel!

