A natural problem you need to address when you begin developing packages is how to insure your package can be universally imported with your local Python installation. Specifically, suppose you clone the `tts_diet` repo. To run it from the command line interface, you would need to be able to issue a command line like this

```
python -m tts_diet -i input.xlsx -o output.xlsx
```

from anywhere in your file system. Similarly, you might need to be able to run the unit tests (i.e. perhaps by launching the `test_tts_diet.py` file directly, or by incorporating it into a GUI like nose). You might also want to `import tts_diet` from a notebook. In general, even though `tts_diet` hasn't been installed from a .whl file or with pip, you want your Python environment to behave as if it had. 

There are two approaches to solving this problem. Use a .pth file or edit the PYTHONPATH environment variable. Let's assume that by cloning `tts_diet` you have created the directory `/Users/georgeforeman/src/tts_diet`. To be clear, this is the **repo** directory. The package directory is itself a child of the repo directory. When you cloned `tts_diet`, you created it at  `/Users/georgeforeman/src/tts_diet/tts_diet`. For both method we illustrate below, would want to extend the Python path to include the **repo** directory (and not the package directory). 
