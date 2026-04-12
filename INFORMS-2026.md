Materials relevant to [this](https://meetings.informs.org/wordpress/analytics/speaker/peter-cacioppi/) talk.

Here is the [original](https://docs.google.com/presentation/d/1rcwtWfTE8_zJzURXuXWPDL13lIjiV356/edit?usp=sharing&ouid=117817121268052967001&rtpof=true&sd=true) slide deck.  [Here](https://docs.google.com/presentation/d/1s9Hv5HzuNicCqtbkMWW7htvq7RyjRbh2/edit?usp=sharing&ouid=117817121268052967001&rtpof=true&sd=true) is the slide deck I used.

Examples of productionized repos are [here](https://github.com/ticdat/tts_diet), [here](https://github.com/ticdat/tts_netflow_a) and [here](https://github.com/ticdat/tts_netflow_b).

Single file examples are all under [here](https://github.com/ticdat/ticdat/tree/master/examples). I use single file examples as a convenience. It's easy to create a productionized repo from an `import` friendly such as [this](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/diet/diet.py) or [this](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/netflow/netflow_pd.py).

Note that examples made with `TicDatFactory` will render the data tables in dict-of-dict format. If you want your solve function to see data tables as `pandas.DataFrame` objects, then use `PanDatFactory`. That said, a client programmer (aka Acme Bob) of a `TicDatFactory` example can still pass data `pandas.DataFrame` tables, as demonstrated [here](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/netflow/netflow_other_data_sources.ipynb). 

`TicDatFactory` and `PanDatFactory` are very similar to each other from the perspective of a client programmer. Duplicate row checks are handled slightly differently, but its largely a matter of taste as to which you choose. If you're looking for a thin, shim library sits on top of `pandas` and facilitates data organization and validation, then use `PanDatFactory`.



[Here](https://github.com/ticdat/ticdat/blob/master/examples/expert_section/notebooks/enhancing_gurobi_optimods_with_ticdat.ipynb) is the notebook critical of `gurobi_optimods` (love = perpetual criticism).  

Feel free to use the [issues](https://github.com/ticdat/tidy_tested_safe/issues) of this repo to leave public questions. I'll tag them and leave them up for a while.

