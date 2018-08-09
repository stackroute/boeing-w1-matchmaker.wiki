***javascript
![](https://github.com/shaheed10/Project_images/blob/master/Untitled%20Diagram.png)

***
***javascript
Input:

{
	"profileId": "1",
	"organizationName": "Morgan Stanley",
	"Role": "software Developer",
	"startDate": "01/06/2009",
	"endDate": "01/09/2015",
	"message": "create"
}

***
***javascript

Output:

{
	"SourceNodeType": "Experience",
	"SourceNodeProperty": {
		"profileId": "1",
		"organizationName": "Morgan Stanley",
		"Role": "software Developer",
		"startDate": "01/06/2009",
		"endDate": "01/09/2015"
	},
	"TragetNodeType": "Profile",
	"TargetNodeProperty": {
		"id": "1"
	},
	"RelationshipName": "",
	"RelationshipProperty": {
		"ExperienceWeight": "9"
	},
	"Message": "Create"
}
***javascript