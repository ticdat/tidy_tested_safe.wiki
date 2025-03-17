_FYI –  [Austin Bren](https://github.com/austin-bren) contributed a great deal to this page._

# Approaches to Python Dependencies

There are several ways to specify and share dependencies when developing Python packages or applications. The most common methods include:

1. **No Explicit Dependencies**  
   If your code relies solely on the Python Standard Library or can gracefully handle missing optional libraries, you may not need any dependency list at all.

2. **A Top-Level `requirements.txt` File**  
   Placing a file named `requirements.txt` at the root of your repo allows anyone to replicate your environment by running:  
   ```bash
   pip install -r requirements.txt
   ```
   This is a straightforward approach often used for quick development workflows or small-to-medium projects.
3. **Declaring Dependencies in `setup.py` (Referencing `requirements.txt`)**  
   You can read directly from your `requirements.txt` within `setup.py` so that all listed dependencies install automatically when someone runs `pip install your_package`:
   ```python
   from setuptools import setup, find_packages

   with open("requirements.txt") as f:
       required = f.read().splitlines()

   setup(
       name="my_package",
       version="0.1.0",
       packages=find_packages(),
       install_requires=required
   )
   ```
   This approach maintains a single source of truth for your dependencies while still ensuring they’re automatically installed.

4. **Declaring Dependencies in `pyproject.toml`**  
   Modern Python packaging allows you to include dependencies in a `pyproject.toml`. For instance:

   ```toml
   [project]
   name = "my_package"
   version = "0.1.0"

   [project.dependencies]
   pandas = ">=1.5,<2"
   numpy = ">=1.24,<2"
   ```
## Which Approach is best?

I typically use **bullet point 2** to deploy my code in a production environment. I’ve collaborated with software engineers who manage the target environment and they prefer having a separate `requirements.txt` step. There’s value in clearly separating external dependencies—this precaution ensures changes are deliberate and well-tested. Bear in mind that this approach also involves running my test suite on the target environment, so well-tested here means something quite deliberate and rigorous. 

That said, if your workflow is more aligned with PyPI best practices, then **bullet point 3** or **bullet point 4** is the way to go. Both approaches embed dependencies directly into your packaging configuration, so anyone installing your package automatically gets the right libraries.

## Anaconda Environment Management (Detailed Walkthrough)

Below is a concise guide to using the Anaconda package manager, contributed by [Austin Bren](https://github.com/austin-bren). If you’ve never used conda environments, it’s a fast and reliable way to create isolated development environments.

1. **Check Your Anaconda Installation**  
```bash
conda --version
```
If `(base)` appears in your terminal prompt, you’re in the base environment.

2. **Create and Activate a New Environment**  
```bash
conda create --name specialenv python=3.8
conda activate specialenv
```
You’ll see your prompt change from `(base)` to `(specialenv)`.

3. **Install Packages**  
```bash
pip install pandas
```
After installing, you can run:
```bash
pip freeze
```
to see the dependencies in the current environment.

4. **Export Dependencies**  
```bash
pip freeze > requirements.txt
```
Anyone can replicate your environment by installing that file into a fresh environment:
```bash
conda create --name clonedspecialenv python=3.8
conda activate clonedspecialenv
pip install -r requirements.txt
```

5. **Remove Environments**  
When you’re done, you can remove an environment:
```bash
conda activate base
conda env remove --name clonedspecialenv
conda env remove --name specialenv
```

### Tips and Shortcuts

- A handy [conda cheatsheet](https://twitter.com/rasbt/status/1541425752750579713/photo/1) is available, or you can run:
```bash
curl http://cheat.sh/conda-create
curl http://cheat.sh/conda
```
- [Mamba](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html) is a drop-in, faster replacement for conda. You can install it with conda, then just use `mamba` instead.
