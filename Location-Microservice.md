![](https://github.com/vikramIH/html/blob/79c157860abef085720662b1c93af65b46ae81ef/Untitled%20Diagram.jpg?raw=true)

Input:
"sections":
        [{
            "section_id": "LOCATION",
            "chicklets": [{
                           "chickletid": "CURRENT LOCATION",
                           "chicklet_data":
		                   {
					    "profile_id": {
						"value": "2"
					    },
                                            "Address": {
						"value": "No.123, 7th Block, Kormangala",
                                                "question": "I live at"
					    }
                                             "City": {
						"value": "Bengaluru",
                                                "question": "Enter Town/City"
					    }
                                             "Pin": {
						"value": "560012",
                                                "question": "Enter PIN code"
					    }
                                             "State": {
						"value": "Karnataka",
                                                "question": "Enter your State"
					    }
                                            "Country": {
						"value": "India",
                                                "question": "Enter Country"
					    }
                                            
                                            
		                   }
                           }, 
                           
                           {
                           "chickletid": "PREVIOUS LOCATION",
                           "chicklet_data":
		                   {
					    "profile_id": {
						"value": "2"
					    },
					    
					    "Address": {
						"value": "No.321, 1st Block, Malleshwaram",
                                                "question": "I live at"
					    }
                                             "City": {
						"value": "Bengaluru",
                                                "question": "Enter Town/City"
					    }
                                             "Pin": {
						"value": "560012",
                                                "question": "Enter PIN code"
					    }
                                             "State": {
						"value": "Karnataka",
                                                "question": "Enter your State"
					    }
                                            "Country": {
						"value": "India",
                                                "question": "Enter Country"
					    }
                                            
                                            
		                   }
                          }]

        }]

Output
{
    "SourceNodeType": "Location",
    "SourceNodeProperty": {
        "City": "Bangalore",
        "State": "Karnataka",
        "Country": "India"
        },

    "TragetNodeType": "Profile",
    "TargetNodeProperty": { "id": "1" },

    "RelationshipName": "",
    "RelationshipProperty": {
        "Weight": ""
    },

    "Message": "Create"
}
