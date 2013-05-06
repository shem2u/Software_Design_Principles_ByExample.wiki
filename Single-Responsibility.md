This is the first component developed for [Fantastic Facilities](https://github.com/shem2u/Software_Design_Principles_ByExample/wiki/Fantastic-Facilities).
This section of the narrative will focus on the JobProcessor object and how it's violation of the [Single Responsibility Principle](http://www.objectmentor.com/resources/articles/srp.pdf) affected the software's ability to grow and change as requirements are better understood.

## Initial Design Goals
This object is intended to support a job scheduling feature of the larger facilities management suite.  The intent is to allow building administrators to request jobs to be performed via the tool.  It should validate the job can be performed and then schedule the work with an available engineer.  All of the buildings are connected via high speed, reliable connections so this code will be running on a server in the School District's data center.

Initial Story 
> As a Building Administrator

> I want to request an engineer perform a task

> So that I can ensure my building functions as required

Initial Scenario:  
> Given an Administrator with a task to be performed

> And the task exists in the system

> And the task does not have a requested due date in the past

> When the Administrator submits the request

> Then the system should accept the request

> And schedule an engineer to begin the job on the first available date

### The Software Design
The design was simple - a single [object](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/An_Initial_Design/JobProcessor.cs) with an algorithm to validate the request and save it as a scheduled job in the jobs database.

## New Requirements
The system was deployed and functioned as designed but an issue was discovered - the Engineering Team could only accommodate an average of 4 jobs a day.  The system had no constraints on the number of jobs that could be scheduled for a given day.  Most of the time - and for the first several weeks of the system's life - this did not present an issue, but eventually several days were overbooked and the team had to work extra hours to accommodate the requests.  It was requested that the system be altered to limit the number of jobs per day to 4.

Success Scenario:
> Given a Building Administrator with rights to request jobs

> And no more than 3 jobs currently scheduled for the requested day

> When the Administrator submits the job request

> Then the System should accept the request

> And Schedule the work to be started on the requested day
 
Too Many Requests Scenario:
> Given a Building Administrator with rights to request jobs

> And more than 4 jobs currently scheduled for the requested day

> When the Administrator submits the job request

> Then the System should reject the request

### The Software Design
The design for these new requirements wasn't significantly different from the intial design.  The [JobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_1/JobProcessor.cs) object was altered to use the new validation rules and return an error if the requested day was booked.

## Even Newer Requirements
The updated software has been successfully deployed and met the immediate need.  However, it introduced a new issue.  On rare occasions the requested job is urgently needed and should take priority over any existing requests.  After discussing it with the Engineering and Administration staff it is decided that all emergency requests should be accepted and the Engineering staff will decide how to prioritize and execute the requests.  They will be responsible for moving non-emergency requests to later dates to accommodate emergencies.  To make this easier on the staff, all new jobs will be scheduled no earlier than 3 days in the future. The staff will attempt to complete work ahead of schedule if possible and will contact Building Administrators if their request can be met sooner.


Non-Emergency Success Scenario:
> Given a Building Administrator with rights to request jobs

> And no more than 3 jobs currently scheduled for the requested day

> And the requested day at least 3 days in the future

> When the Administrator submits the job request

> Then the System should accept the request

> And Schedule the work to be started on the requested day

Non-Emergency Date is too soon Scenario:
> Given a Building Administrator with rights to request jobs

> And no more than 3 jobs currently scheduled for the requested day

> And the requested day less than 3 days in the future

> When the Administrator submits the job request

> Then the System should reject the request


Emergency Request Scenario:
> Given a Building Administrator with rights to request jobs

> And an emergency request

> When the Administrator submits the job request

> Then the System should accept the request

> And schedule the job on the requested date

> And send an text message to the Engineer staff including how many jobs are scheduled

### The Software Design
The software team didn't want to clutter up a single object with the responsibility for both emergency and regular job requests so the decision was made to update the validation in the [JobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/JobProcessor.cs) to meet the new earliest allowable date and then to create a child object to handle the emergency behaviors.  The [UberJobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/UberJobProcessor.cs) was created to handle emergency scenarios while defering regular behaviors to the base class.

## Single Responsibility
The Principle from Robert Martin's original [article](http://www.objectmentor.com/resources/articles/srp.pdf):
> THERE SHOULD NEVER BE MORE THAN ONE REASON FOR A
CLASS TO CHANGE

If you want another explaination of the principle, [Los Techies](http://lostechies.com//) created an [ebook (pdf)](http://lostechies.com/wp-content/uploads/2011/03/pablos_solid_ebook.pdf) that covers all the SOLID Principles.

### The harm
If you haven't guessed by now, the all versions of the JobProcessor are violating the Single Responsibility Principle (SRP).  If that wasn't clear in the original implementation our changes should've tipped us off to the situation:

1. The first change required us to alter the class for validation purposes.
2. The second set of requirements required the class to change again for validation, but also for flow control (emergency vs. regular) and scheduling (emergency and regular).

Although we put the emergency/regular flow control and emergency behavior in the [UberJobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/UberJobProcessor.cs), it is tightly coupled to the regular behavior in the [base](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/JobProcessor.cs) class.  Inheritance is an ISA (Is A) relationship and therefore [UberJobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/UberJobProcessor.cs) is a [JobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/JobProcessor.cs) and will be affected by changes in the base class.  We can (and have) put tests around the base class behaviors to provide a safety net and changes to regular request behaviors will (probably) not require us to alter the child class.  But it would still be prudent to regression test all child classes if the base classes is altered.

So, is this bad?  

Modularity has been a cornerstone of software development for most of its existence.  In 1972 David Parnas advocated for the decomposition of software into [modules](http://www.cs.umd.edu/class/spring2003/cmsc838p/Design/criteria.pdf) and most languages have been created to facilitate modularity from a given perspective - OO, Functional, Concurrency, etc.  The point of this practice is to enable programmers to focus on a single task, do it well, and move on.  Putting too many responsibilities in a class (module) dilutes the value of the class - it makes developers focus on more than a single goal at once, it exposes code that didn't change to defects introduced by code that did, and makes the discovery, isolation, and safe fixing of those defects more challenging.  

With our current base/child class design if we get a new validation requirement we will have to change one or both of our classes.  When we do this, we'll want to regression test all the behaviors (flow and scheduling) of the altered class(es) to make certain we didn't break anything - that's wasteful.  If all of our software exhibits this behavior we can end up wasting a lot of time and money over the (hopefully long) life of the software.  

> As hinted above, we have also misused inheritance in our design.  An ISA relationship is intended to satisfy the case where several objects share a core abstraction (behavior, internal schema, etc.).  One problem with our design is that we only had two objects (emergency and regular if we had built them that way) and that isn't [enough](http://lostechies.com/derickbailey/2012/10/31/abstraction-the-rule-of-three/) for us to truly see an ISA pattern.  Another problem with our design is even more fundamental - the [UberJobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/UberJobProcessor.cs) isn't a [JobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/JobProcessor.cs).  It is really an Emergency JobProcessor who defers to the [JobProcessor](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Feature_Change_2/JobProcessor.cs) if the request isn't an emergency.

Again, is this a Bad Thing?

There is a reason the last word of SRP is Principle and not Rule.  In general, following SRP is a good idea, but there are circumstances where it is not necessary.  If a given module isn't likely to change and/or isn't very critical to the primary purpose of the software then maybe it is good enough.  As long as we have [tests](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples_Tests/Single_Responsibility/Feature_Change_2_Specification.cs) for it we can always safely [refactor](http://www.refactoring.com/) it later.  In this specific instance, our (Uber)JobProcessor is an important part of the software and it is undergoing a lot of change so - the issues created by violating SRP matter.

### A solution
We have one shared responsibility - flow (validation followed by rejection or scheduling) so we should put that in a single [class](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Refactored/JobRequestController.cs).  The remaining two (validation and scheduling) could be put into a class for each but those classes may have to change for one type of request (emergency/regular) and not the other.  With that in mind, why don't we create a validation class for [emergency requests](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Refactored/EmergencyRequestValidator.cs) and one for [regular requests](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Refactored/RegularRequestValidator.cs).  We'll also create a scheduling class for [emergency requests](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Refactored/EmergencyJobScheduler.cs) and one for [regular requests](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/Refactored/JobScheduler.cs).  All the code for this refactored design can be found [here](https://github.com/shem2u/Software_Design_Principles_ByExample/tree/master/src/Software_Design_Examples/Single_Responsibility/Refactored) along with the [tests](https://github.com/shem2u/Software_Design_Principles_ByExample/tree/master/src/Software_Design_Examples_Tests/Single_Responsibility/Refactored).  We've gone from two classes to five but did we get any benefit?

If we have to change how emergency requests are scheduled we have only one class to alter and we don't need to worry about affecting emergency request validation or any of the regular request behavior.  Not only can programmers working with this code focus on a single task, they can do so safely.

This code is not perfect.  In fact, there are other Software Design Principles and/or programming practices being violated, but for now it is good enough.

***
Let's see where [Fantastic Facilities](https://github.com/shem2u/Software_Design_Principles_ByExample/wiki/Fantastic-Facilities) goes next.