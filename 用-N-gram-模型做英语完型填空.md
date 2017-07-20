Welcome to the xing_nlp wiki!
  本文是对shixing_NLP中的用N-gram语言模型做完型填空这样一个NLP项目环境搭建的一个说明，本来想写在README.md中。第一次用github中的wiki，想想尝试一下也不错。
1. 操作系统：
   作为programer，linux自然是首先选择，ubuntu，centos等等都可以。
   我用的是CentOS7.3，之前用Centos6.5各种报错，建议装最新版的linux系统，何为最新版？2016年以后出的linxu系统。
   相关问题，后续给出。
2. 环境搭建：
   以下操作建议用root用户进行。
  2.1 anaconda（python2.7版）这里给出清华大学开源镜像下载链接：
   [anacondapython2.7最新版清华链接](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda2-4.4.0-Linux-x86_64.sh)
  安装方法：
    `bash Anaconda2-4.4.0-Linux-x86_64.sh`
   2.2 安装NLTK
     安装方法：
      `pip install NLTK`
     安装完成后，要在NLTK里下载punkt这个包。
      
   2.3 安装Kenlm
       这个是本文的重点，异常的复杂：
    
      
