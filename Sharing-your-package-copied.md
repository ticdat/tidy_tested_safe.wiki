**Temporary page** 

So I can look at two things at once....

----

----- 
Notes from the May 17 2021 session

```
pip freeze > requirements.txt
```

Ran into [this](https://stackoverflow.com/questions/62885911/pip-freeze-creates-some-weird-path-instead-of-the-package-version) problem. Specifically, `alabaster @ file:///home/ktietz/src/ci/alabaster_1611921544520/work` and similar lines.

We mostly addressed that problem by using 

```
pip list --format=freeze > requirements.txt
```

But that still created a headache. Specifically

```
ERROR: Could not find a version that satisfies the requirement anaconda-client==1.7.2ERROR: No matching distribution found for anaconda-client==1.7.2
```

We then switched gears, and decided the right way to double check that you can reproduce is to clean the anaconda base.

```
conda create --clone base --name base_2
``` 

and then handroll a `requirements.txt` file to install on top of the base. (_Aside - Is there a way to make a new pure base environment even after you've messed up the original base environment?_)

So we hand created `req_4.txt` as 
```
gurobipy==9.1.2
ticdat==0.2.21
```

and then did `pip install -r req_4.txt` while `base_2` was active. This worked, in as much as it did successfully install both `gurobipy` and `ticdat`. Still investigating the `diff` result between that and a virgin base. The diffs were something like this.
```
diff req_6.txt req.txt
```

```
2a3
> anaconda-navigator==2.0.3
39a41,42
> conda==4.10.1
> conda-build==3.21.4
42a46
> conda-token==0.3.0
67d70
< gurobipy==9.1.2
76d78
< install==1.3.4
225d226
< ticdat==0.2.21
```

[Conda cheat sheet](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf).

----

### Anaconda as the baby docker
How to generate the `requirements.txt` file from Anaconda.
1. Ensure the desired anaconda environment (that you wish to share) is active 
   - ```conda activate specialenv```
2. Generate the `requirements.txt` file 
   - ```pip freeze > requirements.txt```

How to use the `requirements.txt` 
1. Ensure the anaconda environment that you want packages installed to is active 
   - ```conda activate anotherspecialenv```
2. Install the `requirements.txt` file to this environment
   - ```pip install -r requirements.txt```

A more detailed walkthrough follows. 

### Simple anaconda environment management walkthrough

First test that anaconda has been installed by opening a terminal and verifying your anaconda version

```
(base) georgef@MacBook-Pro-George-Foreman ~ % conda --version
conda 4.9.2
```

Note the `(base)` in the terminal prompt. This indicates that the `base` environment is currently **active**, so any terminal python or pip commands will refer to `base`.

We can create a new python 3.8 environment called `specialenv` using the following command.

```
(base) georgef@MacBook-Pro-George-Foreman ~ % conda create --name specialenv python=3.8
```

Activate that environment and note the change from `base` to `specialenv`.

```
(base) georgef@MacBook-Pro-George-Foreman ~ % conda activate specialenv
(specialenv) georgef@MacBook-Pro-George-Foreman ~ %
```

We can see a list of environments by the following command.

```
(specialenv) georgef@MacBook-Pro-George-Foreman ~ % conda env list
base                     /opt/anaconda3
specialenv            *  /opt/anaconda3/envs/specialenv
```

We can install packages to this environment since it has been **activated** with a pip command.

```
(specialenv) georgef@MacBook-Pro-George-Foreman ~ % pip install pandas
```

After pandas has been installed, we can observe all installed packages to `specialenv` with the following.

```
(specialenv) georgef@MacBook-Pro-George-Foreman ~ % pip3 freeze
```

This tells us all of the packages that have been installed to `specialenv`. If we want to have someone else replicate our environment, we can give them a `requirements.txt` file, that specifies all the packages and versions your environment is using. The following command exports a `requirements.txt` to your working directory.

```
(specialenv) georgef@MacBook-Pro-George-Foreman ~ % pip3 freeze > requirements.txt
```

If we want to create a new environment identical to `specialenv`, we can use the `requirements.txt` file. For example, if we created another python environment `clonedspecialenv` via `conda create`, we can install the packages in `requirements.txt` by the following command:

```
(specialenv) georgef@MacBook-Pro-George-Foreman ~ % conda activate clonedspecialenv
(clonedspecialenv) georgef@MacBook-Pro-George-Foreman ~ % pip install -r requirements.txt
```

Now `clonedspecialenv` should be identical to `specialenv`. 

Finally, we can clean up any unused environments via the following commands. 

```
(clonedspecialenv) georgef@MacBook-Pro-George-Foreman ~ % conda activate base
(base) georgef@MacBook-Pro-George-Foreman ~ % conda env remove --name clonedspecialenv
(base) georgef@MacBook-Pro-George-Foreman ~ % conda env remove --name specialenv
```

### Should your whl files actually install dependencies

