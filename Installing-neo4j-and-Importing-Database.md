
### Steps to install neo4j in your pc(Ubuntu)

### **Installing Neo4j**

**First we’ll add the repository key to our keychain.**

wget --no-check-certificate -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add -

**Then add the repository to the list of apt sources.**

echo 'deb http://debian.neo4j.org/repo stable/' | sudo tee /etc/apt/sources.list.d/neo4j.list

**Finally update the repository information**

sudo apt update

**now Install Neo4j**

sudo apt install neo4j

The server should have started automatically or you can start it with

sudo service neo4j start

If necessary the server can be stopped with

sudo service neo4j stop

## Import data into your neo4j database using neo4j commands

To import the data into your neo4j database you first need to download the data from

<link>

then stop the service using the 

sudo service neo4j stop

**Now use this command to import data:**

sudo neo4j-admin load --from=/home/simran/Desktop/graph.db.dump --database=graph.db --force

/home/simran/Desktop/graph.db.dump -> path of the downloaded file 

Now to start the service again first run this command:

sudo neo4j start and
 
then start the service using the 

sudo service neo4j start

To check the status of your neo4j service this command can be used:

sudo service neo4j status
