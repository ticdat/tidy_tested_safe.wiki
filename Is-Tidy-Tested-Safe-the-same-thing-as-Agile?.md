The guiding principles of Tidy, Tested, Safe are as follows.

_The traditional roles of "consultant" and "programmer" are blurring together into the new role of "Data Scientist". Agile is the most appropriate software methodology for managing this trend._

At the risk of starting a religious war, [Agile](https://en.wikipedia.org/wiki/Agile_software_development) is the most important form of software methodology being used today. If it isn't the most popular, then it ought to be. Certainly most of the data scientists I have worked with are at least aware of Agile, and will give some indication that they prefer to work that way. However, when push comes to shove, even very talented people will often do a much better job of participating in the daily scrum meeting then with building quality regression tests or designing a reasonable [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product). Tidy, Tested Safe is my attempt to fill that skills gap, particularly with the IEOR community.

Lets consider the 4 core values proclaimed by the [Agile Manifesto](https://agilemanifesto.org/) and frame them within the context of Tidy, Tested, Safe.

### Agile : Individuals and interactions over processes and tools

**TTS : Team hierarchies have flattened as languages and tools have democratized.** The field of IEOR is sadly plagued by legacy technology. While they made sense at the time of creation, IEOR's [math modeling languages](https://www.linkedin.com/pulse/retire-five-grand-old-men-peter-cacioppi/?published=t) (with the sole exception of [AMPL](https://www.linkedin.com/pulse/building-pythonic-mips-ampl-peter-cacioppi/)) are now "technology silos" that impair the communication between data scientists and engineers. Similarly, the app building tools serving the IEOR community often play badly with widely popular project collaboration tools like GitHub and GitBucket.  Of the many advantages to aligning IEOR with Python and Git, the most significant is removing the Tower-of-Babel communication barrier between teammates with different backgrounds and areas of expertise. 

### Agile : Working software over comprehensive documentation

**TTS : Readable code that implements idiot-proof software is more important than documentation.** Specifically questions like "What tables and fields does it require? What are the data integrity rules when populating those tables and fields?" should be easily answered in two ways. First, by reading a clearly defined subsection of the code dedicated to the input data. Second, by playing around with sample input data sets and seeing what sort of integrity error messages are generated. Supporting both of these techniques is far more important than actual documentation.

### Agile : Customer collaboration over contract negotiation

**TTS: The customer won't know exactly what the engine is supposed to do, and he probably isn't fully clear on what the input data is supposed to look like**. As a result, your MVP is obvious - a tool that does nothing but validate the input data. Even if the client won't directly play with such a limited tool, the client will surely give you sample data and you should validate this data before writing a single line of math code.

### Agile : Responding to change over following a plan

**TTS: Once you can agree on the input data, then implement the mathematics in the most granular way possible**. Some features truly do require other features. But to the extent that logic allows, you should iterate as tightly as possible over the cycle of "add a feature, test a feature, seek client feedback". "Test a feature" must involve adding to your data test suite, so that you can be confident that new features, or changes to pre-existing features, don't change the solution results for data sets that ought to remain unaffected.






