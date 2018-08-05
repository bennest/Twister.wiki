# Twister CMDB for Dell/windows 10

## Initial Clojure/Jupyter setup

Following instructions [here](https://s01blog.wordpress.com/2017/12/10/how-to-create-clojure-notebooks-in-jupyter/)

### Install Jupyter in Anaconda

Run anaconda command shell from Windows menu
**Use Administrator mode**

`> conda create -n twister python=3.5`

`> conda activate twister`

`> conda install jupyter`

Just to test it, try `> jupyter notebook`

### Install CloJupyter Kernel
`> git clone https://github.com/roryk/clojupyter`

`> conda install make`

`> cd clojupyter`

`> make`, didn't work, said it was missing uname and lein

`> pip install uname`, didn't work, told me to upgrade pip

`> python -m pip install --upgrade pip`, worked ok I think

`> make`, still choked on missing `uname`

`conda install m2-base`, looks like a Windows Unix library maybe like cygwin or something

`make install` 

