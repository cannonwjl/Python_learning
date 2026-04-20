
@[TOC]([python-base gammer earning(1): setting conda + Jupyter  ])


# 1:introduction 
people should constantly　improve  themselves.
I ofter use Python in my work and studies , However I have not systematically learned Python grammear before.

this is something I wangt to change

I aim to learn Python grammar thoroughly and gain a deeper understanding of it

# 2:computer setting  development environment 

It is ver important to ensure that your computer settings and development environment are properly configured .

If the setup is in corret or complicated , Python may not work properly , and errors may occur

Therefore we need to make sure that our computer setings and development environment are correctly prepared


System Requirements

 -  win : 10 /11
 - python 3.x

 


## (1)  open powershell or command Prompt

```bash
systeminfo
```
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4d4c524addda4b618bf5b082df8349a6.png)
## (2) check  Python  Version  
this order is test python version , Use the following commands to check the installed Python version:
```bash
python --version 

python3 --version

```

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/49259e3d38d24949990c3a468d6face0.png)

## (3) Check pip Version 
this order is test pip version Use tis command to check the pip version
```bash
pip --version 
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1d0b1d7f27814da7ae9c92ef81fe180a.png)




# 3 introduction to Python and conda and Jupyter Notebook



## (1) python 
official website:

URL:[https://www.python.org/](https://www.python.org/)
Python is widely used programming llanguage for developemnt ,data analysis and AI

![python download](https://i-blog.csdnimg.cn/direct/c2c184e1e81d41d49f6f46d200e734fb.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6eaae7076f124b728e73afab2b9c115b.png)


## (2) Anaconda

Anaconda
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8fd956886d2f4c93b74c5fd6fd4a9801.png)
official documentation:
[https://docs.conda.io/projects/conda/en/stable/](https://docs.conda.io/projects/conda/en/stable/)
Anaconda is a distribution that simplifies package management and environment setup 

it is very useful for beginners and data science workflows
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/13736e2c178d4813b0c84afa52fa3302.png)

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3281a4e519f3447fb8c0ecc49d3d81c2.png)


## (3) Jupyter Notebook 

this section explains how to install jupyter Notebook
Open powershell or command prompt（run as administrator ）,then execute
,

```bash
conda install notebook
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1e5a58eb5e4f4cd4be957e4178e843cb.png)
after installation , start jupyter Notebook:

```bash
jupyter notebook
```




## (4) Recommendation 

instead of intsalling packages in the base environment(c:\miniconda3),
it is better to create a new environment:

```bash
conda create -n myenv python=3.10 notebook
conda activate myenv
jupyter notebook
```

# 4 Function Testing
## (1) Create a new file
create a new notebook file in jupyter
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8317ffc55b7a4881a7483c9ce52b0a94.png)
## (2) test code 
Write a simple test program.
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eaef4a05d02447b7811de24f0657a2da.png)


## (4) running code
 ==Shift + Enter==  to run the code.
 ![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6471f2d8efec4e1e8cb36d185160f48c.png)


# 5 problom 
## (1) Cannot Install Jupyter 
Problem:
```bash
conda install notebook → cannot find or install
```


![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7888bb64a5bc4b1cbdc5a6a5f2c83b58.png)

solution:

 - Run as Administrator
 - Or create a new environment


## (2）cannot open jupyter page
sometimes you may see an error when opening the browser

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a9acb85baa384d379ba8e44cd5577470.png)
solution:
open manually in your brower:

```bash
http://localhost:8888
```

# 6 Summary 
this is the beginning of my pthon learning journey.
by setting up the environment correctly , I can focus on learning python more efficiently.

I will continue improving my skills step by step.
