
              ![](https://github.com/shaheed10/Project_images/blob/master/Untitled%20Diagram.png)

```javascript

Input:

{
	"Section": [{
			"section_id": "EXPERIENCE",
			"chicklets": [{
					"chickletid": "WORKEXPERIENCE",
					"chicklet_data": {
						"profile_id": {
							"value": "1"
						},
						"organizationName": {
							"value": "Morgan-stanley",
							"question": "enter Company name worked or working"
						},
						"role": {
							"value": "Software-Developer",
							"question": "please enter designation"
						},
						"startDate": {
							"value": "05/06/2012",
							"question": "please enter starting date"
						},
						"endDate": {
							"value": "05/05/2017",
							"question": "please enter end date if exist"
						}
					}

				]
			}]
	}

```


```javascript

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


```

```javascript
![](https://github.com/shaheed10/Project_images/blob/master/Untitled%20Diagram.png)
```