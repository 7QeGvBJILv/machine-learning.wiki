
Setup Ubunte 16.04 [Python,Jupyter]

1.wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh

2.bash ./Anacon*****.sh

3.vim ~/.bash_profile
 追加： export PATH=/home/******/anaconda3/bin:$PATH
4.python –version

5.sudo apt-get install zip unzip

6.pip install lightgbm

7.pip install hyperopt

8.pip install networkx==1.11

9.conda install pandas-gbq -c conda-forge

10.jupyter notebook --no-browser