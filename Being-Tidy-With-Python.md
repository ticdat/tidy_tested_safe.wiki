Still being fleshed out. Basic gist is "write normal Python".
* Too much code for one file? Then you're making a package.
* Have a `__version__` attribute that remains in synch with tagged branches.
* Automated testing is mandatory. Use `coverage` (or something similar) to generate coverage reports.
* Don't try to make every line of code run super-fast. Readability counts.
* Do use `cProfile` (or something similar) to address code performance bottlenecks.
* You're an engineer not a poet. Don't reinvent Python best practices - learn and follow Python best practices.
