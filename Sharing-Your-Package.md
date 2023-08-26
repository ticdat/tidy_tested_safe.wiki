_FYI - `ticdat` high priest [Austin Bren](https://github.com/austin-bren) contributed a great deal to this page._

As far as I can tell, Python packages fall into three general categories.

 1. No `requirements.txt` file at all.
 1. The `requirements.txt` is easily found in the top level of the repository.
 1. The `requirements.txt` listing is incorporated into the `setup.py` file via `install_requires`.

### Full disclosure - I'm a bit of a bozo in this area

By and large, I've gotten by taking the easy way out and followed the first option. For `ticdat` itself, `requirements.txt` isn't needed because I simply wrap `try/except` around imports that go past the Python Standard Library.  The proprietary packages that I've built for various employers were distributed amongst colleagues that managed just fine by simply running the unit tests and troubleshooting whatever minor hiccups emerged. 

That said, I don't want to be a role model for slipshod engineering. I freely admit I'd be a better engineer if `requirements.txt` was part of my muscle memory. [Robert Boscacci
](https://blog.usejournal.com/why-and-how-to-make-a-requirements-txt-f329c685181e) asks "What clown forgets to include a requirements.txt?".  I prefer "within arms length of software engineering best practices" to "clown", but Robert does make a lot of good points. If need be, I certainly can create a proper `requirements.txt`, simply by following the methodology I share below.

### Foresta is a "No requirements.txt file, no problem" platform.

If you are deploying on Foresta the requirements.txt file will be ignored from the app upload button. If you are using the .whl file upload button to enhance the background packages on the Foresta server, your requirements.txt file might end up doing more harm then good by making server changes that are poorly tested. As a rule of thumb, for Foresta deployment, skipping the requirements.txt file is fine. 

### Make a minimalist requirements.txt file

The next challenge is, how to suss out a minimalist `requirements.txt` file? As Robert says,  you could simply `pip freeze > requirements.txt`, but that would likely create a list far bigger than is truly needed. You want to make the least imposition possible to your fellow developers, and that means creating the smallest `requirements.txt` file that your package requires. 

Robert's (and also Austin's) technique here involves using the Anaconda environment manager. This is what I call the  "mini Docker" technique, as I see a lot of similarity between the Anaconda environment functionality and Docker OS virtualization, with the former having a much shorter learning curve. (Anaconda seems to see this similarity as well, as they now include functionality for creating Docker images.)

At any rate, here are the steps for leveraging Anaconda to make a minimalist `requirements.txt` file.  

* Use `conda create` to create a shiny new environment.
* Use `conda install` (or `pip install`) to install the dependent packages.
* Double check you didn't miss anything by running the unit tests.
* Use `pip freeze > requirements.txt` to make the actual `requirements.txt` file. 

### Using a requirements.txt file

If you're not using `install_requires` in `setup.py` then you should make your `requirements.txt` file available to anyone who wishes to use your package. Under this workflow, the `requirements.txt` is "runnable documentation". That is to say, a colleague could simply study it, and upgrade his Python environment appropriately. Or he could execute `pip install -r requirements.txt` and install all of the dependencies your package requires.

### Incorporating requirements.txt into setup.py

This is the technique that a package like `pandas` uses. If you `pip install pandas` then you will also install all of the `pandas` dependencies. It's up to you to decide whether or not manage dependencies this way. I have heard strong opinions on both sides. 

At any rate, if you follow the [standard repo](https://docs.python-guide.org/writing/structure/) format, then `requirements.txt` is easily incorporated by including the line 
```
install_requires=open('requirements.txt').readlines(),
```
in the `setup` function call in `setup.py`. The full documentation for the `setup` function is [here](https://setuptools.readthedocs.io/en/latest/references/keywords.html).

----

### Austins Anaconda environment management walkthrough

There is a lot of Anaconda documentation online, but Austin has done a nice job of demonstrating the basic steps. If the **Make a minimalist requirements.txt file** section above didn't have enough details for you, then read on.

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


----

[Here](https://twitter.com/rasbt/status/1541425752750579713/photo/1) is a nice cheatsheet that might also be helpful.

Also `curl http://cheat.sh/conda-create` and `curl http://cheat.sh/conda `

Finally, `mamba` is a [drop-in conda replacement](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html) that runs faster. Use `conda` to install `mamba`, then just run `mamba` forever.






 
