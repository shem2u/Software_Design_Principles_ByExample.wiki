This is the second component developed for [Fantastic Facilities](https://github.com/shem2u/Software_Design_Principles_ByExample/wiki/Fantastic-Facilities).
This section of the narrative will continue to focus on the JobProcessor object as the company looks to add more flexibility into the system.  We'll explore how violating the Dependency Inversion Principle makes that flexibility more difficult than necessary.

## Not all jobs are the same

The System needs to be altered to handle a new type of Job Request - small projects.  Fantastic Facilities and the School District have agreed to a set of standard rates for different types of tasks that need to be performed on these small projects.  It is assumed most of the requests will be familiar to the FF staff - added a small closet, building small structures, minor landscaping improvements, and similar projects.

Initial Story
>As a Building Administrator

>I want to request a small project to be completed

>So that I can make minor improvements to the Facilities


Initial Scenarios:

Success
>Given a well known small project type to be completed

>And an Administrator with rights to make the request

>When the Administrator loads the Job Request page

>And selects "Small Project" as a Job Type

>Then the list of known small project types should be available

>And the known type should be available 

Failure
>Given an Administrator with rights to make requests

>And an unknown small project type

>When the Administrator load the Job Request page

>And selects "Small Project" as a Job Type

>Then the list of known small project types should be available

>And the unknown type should be available

>And a "Request new Project Type" email link should be visible

## The Software Design
The team reviewed these requirements and produced a few refinements:

>Given a known small project type

>When an Administrator selects the type

>Then the Administrator should be prompted for a project "Start" date

>And the earliest possible date should be pre-picked

>And the typical duration for the selected project type should be shown

Next the team created some mockups (using [Balsamiq](http://www.balsamiq.com/)) of the the UI to confirm their design:

![Step1 UI Design](https://raw.github.com/wiki/shem2u/Software_Design_Principles_ByExample/images/initial_ui/step1.jpg)

![Step 2 UI Design](https://raw.github.com/wiki/shem2u/Software_Design_Principles_ByExample/images/initial_ui/step2.jpg)

![Step 3 UI Design](https://raw.github.com/wiki/shem2u/Software_Design_Principles_ByExample/images/initial_ui/step3.jpg)

> First Implementation should tie the UI presentation to a single Job Request Command and the underlying Job Processor.  Demonstrate how this complicates the UI further and further with each change.  Start with same UI, then diverge as requirements/needs diverge.

***

> Discuss the Dependency Inversion Principle (link to Uncle Bob article) then look at alternative approach that separates the commands and follows DI.  (think - UI has URLs for the commands but what they are/do is abstracted and bound inside a well understood abstraction driven from the UI perspective)


***
Let's see where [Fantastic Facilities](https://github.com/shem2u/Software_Design_Principles_ByExample/wiki/Fantastic-Facilities) goes next.