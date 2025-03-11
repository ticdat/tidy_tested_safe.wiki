_Note: This guide shows older but still valid methods (.pth files and PYTHONPATH) for making local code importable. Modern best practices often rely on pip install -e . and a pyproject.toml file. Keep that in mind if you’re looking for the latest recommended workflow._

A natural problem you need to address when you begin developing packages is how to ensure your package can be universally imported with your local Python installation. Specifically, suppose you clone the `tts_diet` repo. To run it from the command line interface, you would need to be able to issue a command line command that looks like this

```
python -m tts_diet -i input.xlsx -o output.xlsx
```

from anywhere in your file system. Similarly, you might need to be able to run the unit tests (i.e. perhaps by launching the `test_tts_diet.py` file directly, or by incorporating it into a GUI like nose). You might also want to `import tts_diet` from a notebook. In general, even though `tts_diet` hasn't been installed from a .whl file or with pip, you want your Python environment to behave as if it had. 

There are two approaches to solving this problem - use a .pth file or edit the PYTHONPATH environment variable. 

Let's start by assuming that you have cloned `tts_diet` and created the directory `/Users/georgeforeman/src/tts_diet`. To be clear, this is the **repo** directory. The package directory is itself a child of the repo directory. When you cloned `tts_diet`, you created it at  `/Users/georgeforeman/src/tts_diet/tts_diet`. For both methods we illustrate below, we want to extend the Python path to include the **repo** directory (and not the package directory). 

### Use a .pth file

Using a .pth file is my preferred method. The .pth file simply lists the repo directories of all the packages under development. For example, a developer working on both `tts_diet` and `ticdat` could have a .pth file that looked like this

```
/Users/georgeforeman/src/ticdat
/Users/georgeforeman/src/tts_diet
```

If the developer instead decided to test `tts_diet` against the version of `ticdat` installed from pypi, they could `pip install ticdat` and edit their .pth file to look like this

```
#/Users/georgeforeman/src/ticdat
/Users/georgeforeman/src/tts_diet
```

or like this

```
/Users/georgeforeman/src/tts_diet
```
(That is to say, the .pth file respects Python comments). 

[This](https://stackoverflow.com/questions/122327/how-do-i-find-the-location-of-my-python-site-packages-directory) link describes the two locations (i.e. the two site-package directories) that Python searches for .pth files. There can be multiple .pth files in both directories.  

My recommendation is to create a single, easily identified file. For example, a name like `georgeforeman.pth` is easy to find. You can then easily locate and edit this file as needed. The per-user site packages directory is clearly the safer place for this file. Specifically, I put my `georgeforeman.pth` file in the directory identified by 

```
python -m site --user-site
```

If the directory identified by this command doesn't exist, just go ahead and create it (to include creating parent directories as needed).

### Set the PYTHONPATH

There is also an optional environment variable called PYTHONPATH. For the case where a developer was simultaneously developing `ticdat` and `tts_diet` both, you could set it to be equal to the following.

```
/Users/georgeforeman/src/tts_diet:/Users/georgeforeman/src/ticdat
```

This technique could be done in lieu of, or in addition to, the use of a .pth file.

### Troubleshooting ModuleNotFoundError

Regardless of which path you use, you might encounter a confusing `ModuleNotFoundError` error (or equivalently, a "No module named" message from the command line). The troubleshooting here is 

```
import sys
sys.path
```

This should be a list of directories. The **repo** directory (i.e. the parent directory of the package directory) needs to be in this list.

