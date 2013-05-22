The worklog query can be accessed from the link below:
http://myjira/rest/jira-worklog-query/1.0.0-SNAPSHOT/find/worklogs

The query returns the worklogs that belong to the specified interval. The query considers the startdate value of the worklog.

GET parameters of the worklogs query:
* startDate - The start date from which the worklogs can be viewed with the format yyyy-MM-dd. It is a required field! The query is run from the beginning of the given day (00:00:00).
* endDate - The end date until which the worklogs can be viewed in the format yyyy-MM-dd. This field is optional and its value is the current date by default. The query is run until the end of the given day (23:59:59).
* user - The name of the JIRA user whose worklogs are to be listed. Optional, but either a user or a group parameter has to be defined.
* group - The name of the JIRA user group. The worklogs of the users added to this group are filtered.  Optional, but either a user or a group parameter has to be defined.
* project - The key parameter of a JIRA project. Unless it is defined, all projects are queried, otherwise only the ones under the defined project.
