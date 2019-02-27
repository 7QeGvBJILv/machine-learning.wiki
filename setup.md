
Setup Ubunte 16.04 [Python,Jupyter]

1.wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh

2.bash ./Anacon*****.sh

3.vim ~/.bash_profile<br>
 追加： export PATH=/home/******/anaconda3/bin:$PATH
4.python –version

5.sudo apt-get install zip unzip

6.pip install lightgbm<br>
  pip install xgboost<br>

7.pip install hyperopt

8.pip install networkx==1.11

9.conda install pandas-gbq -c conda-forge

10.jupyter notebook --no-browser

11.gcloud compute --project "project name" ssh --zone "zone name" "instance name"  --ssh-flag "-L port:localhost:port"

12.CPUとメモリ使用状況をモニタリング<br>
 インストール：sudo apt-get install dstat<br>
 監視：dstat -lm

13. change user
 sudo su - user_name

14. backend running : nohup **** &

15. Kaggle API:
    pip install kaggle<br>
    http://www.currypurin.com/entry/2018/kaggle-api