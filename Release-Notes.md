## Worklog Query version 1.2.1

### Bugfix release:  
* sometimes wrong startTime in worklogs result based on timezone

## Worklog Query version 1.2.0

###Improvements (/find/worklogs):  
* new optional parameter called "fields" which defines additional fields to return. Available fields are: comment, updated. 
* querying worklogs now performed by plain sql search 
* minor performance improvements  

###New features (/find/worklogsByIssues):  
* summarize the worked seconds by issues between the given dates, for the given user(s) 
* the returned issues can be filtered by a jql expression 
* additional fields can be added by the "fields" parameter, just like in the jira api

## Worklog Query version 1.1.1

### Bugfix
* Fixed an issue where the JSON response contained the userkey instead of the username.

## Worklog Query version 1.1.0

### New feature
* Querying worklogs modified during an interval.

## Worklog Query version 1.0.0
Worklog Query released.