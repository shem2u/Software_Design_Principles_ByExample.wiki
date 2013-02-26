This is the first component developed for [Fantastic Facilities](https://github.com/shem2u/Software_Design_Principles_ByExample/wiki/Fantastic-Facilities).
This section of the narrative will focus on the JobProcessor object and how it's violation of the Single Responsibility Principle affected the software's ability to grow and change as requirements are better understood.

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
The design was simple - a single [object](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/An_Initial_Design/JobProcessor.cs) with an algorithm to validate the request and saved the request as a scheduled job in the jobs database.

## New Requirements
The system was deployed and functioned as designed but an issue was discovered - the Engineering Team could only accommodate an average of 4 jobs a day.  The system had no constraints on the number of jobs that could be scheduled for a given day.  Most of the time - and for the first several months of the system's life - this did not present an issue, but eventually several days were overbooked and the team had to work extra hours to accommodate the requests.  It was requested that the system be altered to limit the number of jobs per day to 4.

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
### The Software Design
## Single Responsibility
### The harm
### A solution