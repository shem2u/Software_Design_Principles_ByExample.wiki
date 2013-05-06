This is the second component developed for [Fantastic Facilities](https://github.com/shem2u/Software_Design_Principles_ByExample/wiki/Fantastic-Facilities).
This section of the narrative will continue to focus on the JobProcessor object as the company looks to add more flexibility into the system.  We'll explore how violating the Dependency Inversion Principle makes that flexibility more difficult than necessary.

## Not all jobs are the same

The System needs to be altered to handle a new type of Job Request - small projects.  Fantastic Facilities and the School District have agreed to a set of standard rates for different types of tasks that need to be performed on these small projects.  It is assumed most of the requests will be familiar to the FF staff - added a small closet, building small structures, minor landscaping improvements, and similar projects.
***
Let's see where [Fantastic Facilities](https://github.com/shem2u/Software_Design_Principles_ByExample/wiki/Fantastic-Facilities) goes next.