Welcome to the boeing-w1-matchmaker wiki!

**Problem statement**  :-

We are trying to solve the matchmaking problem in the domain of IT skills.

The problem is how to find a stable matching between two entities: A search entity and a Profile entity. We are trying to do a matching by mapping from the elements of one entity to the elements of the other.

A user can create profiles in the system. The system is responsible for indexing the profile against an ontology of skills and other attributes, such as city, projects, organization, and so on.

The system has been conceived as an incrementally evolving one with frequent delivery cycles, and therefore we went for the microservices architectures. To get the system functional wityhin a short notice, our team members had to work independently with minimal interactions between us - another key reason for selecting the MMicroservices architecture.



**********************************************************************************************************
**Objective**

Our Objective is to Create an efficient matchmaking algorithm which is suitable to map the organisation's requirements to assign the perfect match. The idea is to solve the problem which persists regarding the matchmaking algorithm as it is not always efficient.

Given below is the rudimentary workflow that guides a user to post , update and delete his profile.


![Architecture](https://github.com/stackroute/boeing-w1-matchmaker/blob/v1.0.0/WorkFlow.jpg)
