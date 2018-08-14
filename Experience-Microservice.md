
```javascript

Input:

{
	"Section": [{
			"section_id": "EXPERIENCE",
			"chicklets": [{
					"chickletid": "WORKEXPERIENCE",
					"chicklet_data": {
						"profileId": {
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
		"role": "software Developer",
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


![](https://github.com/shaheed10/Project_images/blob/master/Untitled%20Diagram.png)


```javascipt
Docker

//Dockerfile in Spring STS

FROM java:8

RUN mkdir /src

WORKDIR /src

COPY target/experience-microservice-0.0.1-SNAPSHOT.jar /src/user.jar

EXPOSE 8080

RUN sh -c 'touch /src/user.jar'

ENTRYPOINT ["java","-jar","/src/user.jar"]


//DockerCompose file
version: '2.1'

services:

  exp-service:
    build: experience-microservice/
    image: exp-service
    restart: always
    network_mode: "host"
    hostname: localhost
    ports:
      - 8080:8080
    healthcheck:
      test: "exit 0"

```