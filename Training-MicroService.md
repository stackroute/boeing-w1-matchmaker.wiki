Input:

{
 "profileId" : "1",
 "trainingName" : "Java Developer program",
 "trainingId" : "123AS",
 "authority" : "Stackroute",
 "duartion" : "3 months",
 "skillsTested" : "Java,Angular"
 "Message": "Create"
}


output:

{
 "SourceNodeType" : "Training",
 "SuorceNodeProperty":{
   "profileId":"1",
   "trainingName" : "Java Developer program",
   "trainingId" : "123AS",
   "authority" : "Stackroute",
   "duartion" : "3 months",
   "skillsTested" : "Java,Angular"
 },
 
 "TargetNodeType":"Profile",
 "TargetNodeProperty":{
          "id":"1"
     },
  "RelationshipName":"has",
  "RelationshipProperty": {
        "TrainingWeight": "5"
    },
  "Message":"Create"
}