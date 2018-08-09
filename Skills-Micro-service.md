![](https://github.com/Rajsrdjnaik/Assignment_2/blob/master/Untitled%20Diagram.png)
Input:

{
"sections": [
            {"profile_id":{
		        "value": "2", 
            }
            "section_id": "SKILLS",
            "chicklets": [{
                "chickletid": "SKILL",
                "chicklet_data": {
                    ,
		    "skill": {
                        "value": "Angular ", "question":"please specify the skill"
                    },
                    "level": {
                        "value": "5 ", "question":"Out of 10, I rate myself"
                    },
                    "no_of_months": {
                        "value": "26 ", "question":"Number of months I worked on this skill"
                    },
                    "further_usage": {
                        "value": " ", "question":"In future, I plan to use the skill in"
                    }
		}]
            }]
}

Output:

		{
		    "SourceNodeType": "Skills",
		    "SourceNodeProperty": {
			"skill": "Angular",
			"level": "5"
		    },
		    "TragetNodeType": "Profile",
		    "TargetNodeProperty":{"id":"1"},
		    "RelationshipName": "has_skill",
		    "RelationshipProperty": {
			"weight": "5"
		    },
		    "Message": "Create"
		}