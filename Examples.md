The URLs of the examples represent the working of the plugin 2.x version. More about the plugin [REST API version](https://github.com/everit-org/jira-worklog-query-plugin/wiki/REST-API-verison).

# Example 1
```
JIRA_URL/rest/jira-worklog-query/1/find/worklogs?startDate=2012-12-12&endDate=2013-01-12&user=testuser
```
It returns each worklog created by the testuser between 2012.12.12 and 2013.01.12 according to the permissions of user running the query.

A possible response:
```
[[
    {
      "id":11000,
      "duration":14400,
      "startDate":"2013-01-07T08:00:00Z",
      "userId":"testuser",
      "issueKey":"TEST-1"
    },
    {
      "id":11100,
      "duration":17100,
      "startDate":"2013-01-08T08:30:00Z",
      "userId":"testuser",
      "issueKey":"TEST-1"
    }
]]
```
   Example response with added "fields=comment" parameter:
	
```
[[
    {
      "id": 103849,
      "startDate": "2015-01-10T10:15:00+0100",
      "issueKey": "TEST-7",
      "userId": "test@everit.biz",
      "duration": 3900,
      "comment": "Comment of test worklog"
    },
    {
      "id": 103947,
      "startDate": "2015-01-10T00:00:00+0100",
      "issueKey": "TEST-38",
      "userId": "test@everit.biz",
      "duration": 17100,
      "comment": "Some important comment"
    }
]]
```
# Example 2
```
JIRA_URL/rest/jira-worklog-query/1/find/worklogs?startDate=2012-12-12&group=test group&project=TEST
```
From 2012.12.12 till today (let the current example date be 2013.01.30), the testgroup members’ worklogs that belong to the project with the TEST key are all returned. In case the authenticated user has no permission to access the project, an empty list is returned.

A possible response:
```
[[
    {
      "id":11000,
      "duration":14400,
      "startDate":"2013-01-07T08:00:00Z",
      "userId":"testuser",
      "issueKey":"TEST-1"
    },
    {
      "id":11100,
      "duration":17100,
      "startDate":"2013-01-08T08:30:00Z",
      "userId":"testuser",
      "issueKey":"TEST-1"
    },
    {
      "id":11110,
      "duration":17100,
      "startDate":"2013-01-09T08:30:00Z",
      "userId":"testUser2",
      "issueKey":"TEST-2"
    }
]]
```
In this example, testUser and testUser2 are members of the test group. The issues with the codes TEST-1 and TEST-2 belong to the TEST project.

# Example 3
If the authenticated user does not have permission to access the TEST project, the response is an empty list:
\[\[]]

# Example 4
```
JIRA_URL/rest/jira-worklog-query/1/find/updatedWorklogs?startDate=2012-12-12&group=test group&project=TEST
```
During the interval between 2012.12.12 and 2013.01.12, all the worklogs modified by the testuser are returned from every project to which the user has access to.

A possible response:
```
[[
    {
      "id":11000,
      "duration":14400,
      "startDate":"2013-01-07T08:00:00Z",
      "userId":"testuser",
      "issueKey":"TEST-1"
    }
]]
```
The response is similar to the one in the first example, but the last worklog is missing from the response. One possible explanation for that may be that the testuser modified the worklog description to 2013.01.13. Therefore, the updateWorklogs query does not return it any longer, while a worklog query would return the results of the first example henceforward.

#Example 5
```
JIRA_URL/rest/jira-worklog-query/1/find/worklogsByIssues?startDate=2015-01-10&endDate=2015-01-11&user=testuser
```

A possible response:
```
	{
	  "startAt": 0,
	  "maxResults": 25,
	  "total": 2,
	  "issues": [
	    {
	      "id": "13405",
	      "self": "http://localhost:8080/rest/api/2/issue/13405",
	      "key": "TEST-1",
	      "timespent": 1440
	    },
	    {
	      "id": "13406",
	      "self": "http://localhost:8080/rest/api/2/issue/13406",
	      "key": "TEST-2",
	      "timespent": 35760
	    }
	  ]
	}
```

   Example response with "fields=summary,progress" parameter:
	
```
	{
	  "startAt": 0,
	  "maxResults": 25,
	  "total": 1,
	  "issues": [
	    {
	      "id": "13411",
	      "self": "http://localhost:8080/rest/api/2/issue/13411",
	      "key": "NEW-1",
	      "fields": {
	        "progress": {
	          "progress": 84000,
	          "total": 84000,
	          "percent": 100
	        },
	        "summary": "new issue1"
	      },
	      "timespent": 67080
	    }
	  ]
	}
```