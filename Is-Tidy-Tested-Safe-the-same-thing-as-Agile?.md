The guiding principles of Tidy, Tested, Safe are as follows.

_The traditional roles of "consultant" and "programmer" are blurring together into the new role of "Data Scientist". Agile is the most appropriate software methodology for managing this trend._

At the risk of starting a religious war, [Agile](https://en.wikipedia.org/wiki/Agile_software_development) is the most important form of software methodology being used today. If it isn't the most popular, then it ought to be. Certainly most of the data scientists I have worked with are at least aware of Agile, and will give some indication that they prefer to work that way. However, when push comes to shove, even very talented people will often do a much better job of participating in the daily scrum meeting then with building quality regression tests or designing a reasonable [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product). Tidy, Tested Safe is my attempt to fill that skills gap, particularly with the IEOR community.

Lets consider the 4 core values proclaimed by the [Agile Manifesto](https://agilemanifesto.org/) and frame them within the context of Tidy, Tested, Safe.

### Agile : Individuals and interactions over processes and tools**

**TTS : Team hierarchies have flattened as languages and tools have democratized**

**Working software over comprehensive documentation**

**Customer collaboration over contract negotiation**

**Responding to change over following a plan**

In general, these are consistent with the core values of Tidy, Tested, Safe. Let me rephrase these four concepts as they apply to advanced analytics.

**Rather than argue about tools, we should insist on software engineering principles that are language agnostic.** If you want to argue Python versus R versus "tools that don't require programming", then let's just do that somewhere else. My experience is that the best and brightest coming out of IEOR programs right now want to learn Python best practices, and apply them to their work in advanced analytics. While `ticdat` is a useful library for achieving that immediate goal, the general guidance of Tidy, Tested, Safe will help you align Agile with IEOR in any programming language. _Aside - of the four core values of Agile, this first one is the least clear to me. Is it just saying "the most important thing is how people work with software"? If so, its a bit redundant with my other three points, but I can rewrite so my response is more on point._

**Readable code that implements low-defect software is more important than documentation**. Specifically questions like "What tables and fields does it require? What are the data integrity rules when populating those tables and fields?" should be easily answered in two ways. First, by reading a clearly defined subsection of the code dedicated to the input data. Second, by playing around with sample input data sets and seeing what sort of integrity error messages are generated. Supporting both of these techniques is far more important than actual documentation.

**The customer won't know exactly what the engine is supposed to do, and he probably isn't fully clear on what the input data is supposed to look like**. As a result, your MVP is obvious - a tool that does nothing but validate the input data. Even if the client won't directly play with such a limited tool, the client will surely give you sample data and you should validate this data before writing a single line of math code.

**Once you can agree on the input data, then implement the mathematics in the most granular way possible**. Some features truly do require other features. But to the extent that logic allows, you should iterate as tightly as possible over the cycle of "add a feature, test a feature, seek client feedback". "Test a feature" must involve adding to your data test suite, so that you can be confident that new features, or changes to pre-existing features, don't change the solution results for data sets that ought to remain unaffected.