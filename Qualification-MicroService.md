
***
##Input

  {              "profileId": "1",
		"qualification": "Bachelors of Technology",
		"instituteName": "NITW",
		"yearOfJoining": "2014",
		"yearOfCompletion": "2018",
		"stream": "CSE",
		"marks": "78",
                "message":"create"}





***
##Output

{
	"SourceNodeType": "Academics",
	"SourceNodeProperty": {
		"profileId": "1",
		"qualification": "Bachelors of Technology",
		"instituteName": "NITW",
		"yearOfJoining": "2014",
		"yearOfCompletion": "2018",
		"stream": "CSE",
		"marks": "78"
	},
	"TargetNodeType": "Profile",
	"TargetNodeProperty": {
		"id": "1"
	},
	"RelationshipName": "",
	"RelationshipProperty": {
		"AcademicsWeight": "5"
	},
	"message": "Create"
}