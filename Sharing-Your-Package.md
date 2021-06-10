_FYI - `ticdat` high priest [Austin Bren](https://github.com/austin-bren) contributed a great deal to this page._

As far as I can tell, Python packages fall into three general categories.

 1. No `requirements.txt` file at all.
 1. The `requirements.txt` is easily found in the top level of the repository.
 1. The `requirements.txt` listing is incorporated into the `setup.py` file via `install_requires`.

I've gotten by just fine taking the easy way out and following the first option. For  `ticdat` itself, `requirements.txt` isn't needed because I simply wrap `try/except` around imports that go past the Python Standard Library.  The proprietary packages that I've built for various employers were distributed amongst colleagues that were managed just fine by simply running the unit tests and troubleshooting whatever minor hiccups emerged. 

That said, I don't want to be a role model for slipshod engineering. I freely admit I'd be a better engineer if `requirements.txt` was part of my muscle memory. [Robert Boscacci
](https://blog.usejournal.com/why-and-how-to-make-a-requirements-txt-f329c685181e) asks "What clown forgets to include a requirements.txt?", and he makes a lot of good points. If you want to be better than a clown like me, then you should take the `requirements.txt` file seriously.

The next challenge is, how to suss out a minimalist `requirements.txt` file? As Robert says,  you could simply `pip freeze > requirements.txt`, but that would likely create a list far bigger than is truly needed. You want to make the least imposition possible to your fellow developers, and that means creating the smallest `requirements.txt` file that your package requires. Robert's technique here involves using the Anaconda environment manager. also con This is what I call the  "mini Docker" technique, as I see a lot of similarity between the Anaconda environment functionality and Docker OS virtualization, with the former having a much shorter learning curve. (Anaconda seems to see this similarity as well, as they now include functionality for creating Docker images.)

At any rate, here are the steps for leveraging Anaconda to make a minimalist `requirements.txt` file.  








 
