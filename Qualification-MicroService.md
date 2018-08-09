

Sectional View
```javascript
"sections": [{
		"section_id": "ACADEMICS",
		"profile_id": {
			"value": "2"
		},
		"chicklets": [{
				"chickletid": "Qualification",
				"chicklet_data": {
					"Title": {
						"value": "Engineering",
						"question": "What are you qualified in ?"
					}
					"Level": {
						"value": "UG",
						"question": "Upto what level did you study?"
					}
				},

				{
					"chickletid": "Institute",
					"chicklet_data": {
						"InstituteName": {
						"value": "NIT Warangal",
						"question": "Which college did you Study in ?"
					}
					"Location": {
						"value": "Warangal",
						"question": "Where was your college ?"
					}
					"JoiningYear": {
						"value": "2014",
						"question": "When did you join your course ?"
					},
					"CompletionYear": {
						"value": "2018",
						"question": "When did you finish your course ?"
					},
					"Grade": {
						"value": "72",
						"question": "What was your score in the course?"
					},
					"Stream ": {
						"value": "Computer Science",
						"question": "What was the stream in college?"
					}
				}
			]

		}]


***

Output

{
	"SourceNodeType": "Academics",
	"SourceNodeProperty": {
		"profileId": "1",
		"title": "Engineering",
		"level": "UG",
		"instituteName": "NITW",
		"location": "Warangal",
		"joiningYear": "2014",
		"completionYear": "2018",
		"stream": "CSE",
		"grade": "78"
	},
	"TargetNodeType": "Profile",
	"TargetNodeProperty": {
		"id": "1"
	},
	"RelationshipName": "",
	"RelationshipProperty": {
		"AcademicsWeight": "5"
	},
	"Message": "Create"
}
```
![untitled diagram](https://user-images.githubusercontent.com/24988810/43890065-60e50ca8-9be3-11e8-9002-daa51366ef3c.jpg)
