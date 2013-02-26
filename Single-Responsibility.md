This is the first component developed for [Fantastic Facilities](https://github.com/shem2u/Software_Design_Principles_ByExample/wiki/Fantastic-Facilities).
This section of the narrative will focus on the JobProcessor object and how it's violation of the Single Responsibility Principle affected the software's ability to grow and change as requirements are better understood.

## Initial Design Goals
This object is intended to support a job scheduling feature of the larger facilities management suite.  The intent is to allow building administrators to request jobs to be performed via the tool.  It should validate the job can be performed and then schedule the work with an available engineer.  All of the buildings are connected via high speed, reliable connections so this code will be running on a server in the School District's data center.
 
> As a Building Administrator

> I want to request an engineer perform a task

> So that I can ensure my building functions as required

  
Given an Administrator with a task to be performed

And the task exists in the system

And the task does not have a requested due date in the past

When the Administrator submits the request

Then the system should accept the request

And schedule an engineer to begin the job on the first available date

### The Software Design
The design was simple - a single [object](https://github.com/shem2u/Software_Design_Principles_ByExample/blob/master/src/Software_Design_Examples/Single_Responsibility/An_Initial_Design/JobProcessor.cs) with an algorithm to validate the request and saved the request as a scheduled job in the jobs database.

## New Requirements
### The Software Design
## Even Newer Requirements
### The Software Design
## Single Responsibility
### The harm
### A solution