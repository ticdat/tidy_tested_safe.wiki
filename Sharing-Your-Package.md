As far as I can tell, Python packages fall into three general categories.

 1. No `requirements.txt` file at all.
 1. The `requirements.txt` is easily found in the top level of the repository.
 1. The `requirements.txt` listing is incorporated into the `setup.py` file via `install_requires`.

I've gotten by just fine taking the easy way out and following the first option. For  `ticdat` itself, `requirements.txt` isn't needed because I simply wrap `try/except` around imports that go past the Python Standard Library.  That said, I don't want to be a role model for slipshod engineering. I freely admit I'd be a better engineer if `requirements.txt` was part of my muscle memory. [Robert Boscacci
](https://blog.usejournal.com/why-and-how-to-make-a-requirements-txt-f329c685181e) Pythonista asks "What clown forgets to include a requirements.txt?", and he makes a lot of good points. If you want to be better than a clown like me, then you should take the `requirements.txt` file seriously.

The next challenge is, how to suss out a minimalist `requirements.txt` file? As Robert says,  you could simply `pip freeze > requirements.txt`, but that would likely create a list far bigger than is truly needed. You want to make the least imposition possible to your fellow developers, and 







 
