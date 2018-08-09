![](https://github.com/vikramIH/Exercises-HTML-CSS/blob/8b69ac03273868c15b455a369453cbbd0568fee7/Untitled%20Diagram.jpg?raw=true)

**Input:**
"sections":
        [{
            "section_id": "LOCATION",
            "profile_id": {
			   "value": "2"
	                  },
            "chicklets": [{
                           "chickletid": "CURRENT LOCATION",
                           "chicklet_data":
		                   {
					    
                                            "Address": {
						"value": "No.123, 7th Block, Kormangala",
                                                "question": "I currently stay at"
					    }
                                             "City": {
						"value": "Bengaluru",
                                                "question": "in City"
					    }
                                             "Pin": {
						"value": "560012",
                                                "question": "with Pincode"
					    }
                                             "State": {
						"value": "Karnataka",
                                                "question": "in State"
					    }
                                            "Country": {
						"value": "India",
                                                "question": "in Country"
					    }
                                            
                                            
		                   }
                           }, 
                           
                           {
                           "chickletid": "PREVIOUS LOCATION",
                           "chicklet_data":
		                   {					    			    
					    "Address": {
						"value": "No.321, 1st Block, Malleshwaram",
                                                "question": "I lived at"
					    }
                                             "City": {
						"value": "Bengaluru",
                                                "question": "in City"
					    }
                                             "Pin": {
						"value": "560012",
                                                "question": "with Pincode"
					    }
                                             "State": {
						"value": "Karnataka",
                                                "question": "in State"
					    }
                                            "Country": {
						"value": "India",
                                                "question": "in Country"
					    }
                                            
                                            
		                   }
                          }]

        }]

**Output**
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
