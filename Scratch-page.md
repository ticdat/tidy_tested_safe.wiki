[All pairs shortest path](https://www.tutorialspoint.com/all-pairs-shortest-paths#:~:text=The%20all%20pair%20shortest%20path,other%20nodes%20in%20the%20graph) can be easily solved by a "no capacity" mutl-commodity network flow.
 
---
Hicks' Rule

> An analytical app should upload dirty data and then report on data integrity failures as part of the app functionality. An analytical app should not deliberately block the uploading of dirty data. 

Probably makes sense to go further and have a "Hicks' hierarchy of analytical apps".

1. App allows dirty data to be uploaded but fails to provide a data integrity report. "Just barfs" as Jason Judd described it. This is early stage Supply Chain Guru and all the non-ticdat apps built by Opex Analytics. 
1. App doesn't allow dirty data to be uploaded but also fails to give rich error messages when user attempts to upload dirty data. To the best of my understanding, this describes the apps built with LLama.AI.
1. App doesn't allow dirty data to be uploaded and provides rich error messages when user attempts to upload dirty data. This is Logic Net Plus and all the apps in the LogicTools family.
1. App allows dirty data to be uploaded and provides a rich data integrity report. App typically blocks solve on dirty data, but that isn't really needed so long as the data integrity report is generated. This is mature Supply Chain Guru and ticdat-powered apps built for Opex Analytics.

----

Anaconda as Baby Docker.

Austin says
> In my perfect world, a person should be able to generate a minimal environment from requirements.txt file in my github and perfectly run all my stuff.


----
[Test-driven development is double-entry bookkeeping.](https://twitter.com/CompSciFact/status/1384249205674237959)

---

Nutters who don't use source code control at all? Just encourage Google Drive style shared free for all edittng.

Lawyers use document management system. [This](https://www.athennian.com/post/how-we-use-git-to-scale-automation-of-legal-documents) has some discussion on whether a gitbased system might be better.
