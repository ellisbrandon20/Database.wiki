##How To Compile and Run our Application

NOTE: We used the linux.cse.tamu.edu server for this project

NOTE: When running the application we put the PuTTY shell in full screen mode. This helped for when we print our tables because they are large.

1. Once you have pulled our repository ABVP1D4, cd into the folder ABVP1D4
1. Clean and re-compile the parser+engine code by typing "`make clean`" and then "`make all`"
1. Compile the application by typing "`g++ -std=c++11 Application.cpp -o app`"
1. Now to run the application type "`./app`"
1. To run just the Parser+Engine and to test it with an input file type in "`./main <testInput3.txt 2>cerr.txt 1>cout.txt`". This will print all the cout statements to cout.txt and cerr statements to cerr.txt

###Development Log
[Development Log](https://docs.google.com/document/d/1CDZWoGXRz4a87A5GAHhnub_nVgQSoGNXxikPiu07SyQ/edit)

[Final Report](https://docs.google.com/document/d/1QQE9sAOaDBLxEV2Pn_xSmtNCp4WU2i7wh4RBhgdvETE/edit)

[Extra Credit Report](https://docs.google.com/document/d/1L1Pa4JYO83MbhGW639CpbuT8IdLFXVj9hc_kVBIe2Vc/edit)

If you have trouble viewing these links email ellisbrandon20@tamu.edu to obtain access to view


#Design Document
###Section 1 - Purpose of Project/Sub-System
	
The purpose of this project is to develop our own relational database management system (RDBMS).This is a database system based off of a variety of basic elements and connections arranged in tables that makes accessing and manipulating this data from a client faster and easier. Databases are used by a large number of people for a variety of applications everyday. Some examples of their uses include stores which must keep inventory of a large number of supplies, the government which must keep a system for citizen records, and multiplayer video games which have to keep track of players and their items.

In this project we will be designing and implementing a database engine, parser, and application to run a real-world situation where someone needs the use of a database. First we will create our database engine. For the database we have chosen to use vectors of vectors to store all of the data. The structure of these vectors runs like this: vector<Table> which will store relations and inside of the class we will have two more vectors. First we will store the Attributes in a vector which stores the name and types of all columns (attributes) and a boolean value that specifies if this attribute is a key. The second vector is of type Record which is essentially a row of data within a Table. Once the tables have been created we will be implementing relational algebra methods of manipulating these tables , these methods include Selection, Projection, Renaming, Set Union, Set Difference, and Cross Product. The database information will be accessed and manipulated using these basic methods and the Database Manipulation Language (DML) will use them in order to accomplish specific tasks.

For the parser we are going to be using a tree implementation because of its recursive functionality. We need to be able to parse input that has internal commands within commands and we as a team feel that a tree structure can get this task done efficiently. In the case that we run into erroneous input we will detect where the error is and print a message accordingly to the user and continue to the next input command that we receive. We do not want to throw an exception because throwing the exception will cause the program to quit all together which causes save issues and possible loss of data. The parser ultimately will be converting the grammar, which is a simplified API that the application will use, into the more complex DML.

Our application is that of a car dealership. Operating a dealership requires records many variables of sales including who purchased what vehicle from which employees and how much they have paid into the car for the proper continued billing. A dealership also usually has some kind of service department, which needs to know specific details about vehicles which the dealership database can provide more fully and accurately than an individual customer usually can. For this reason we connect the entities differently for the individual uses of the data so it can be most conveniently used. An example of some of the uses of our database would be as previously mentioned the recurring monthly bill calculation and the service department vehicle lookup as well as looking up an employee's sales record to review how well they are doing their job and even viewing which cars were sold over the past year to arrange statistics on which models are more popular in the dealership’s area.

###Section 2 - Definitions of High Level entities in Design

The application is the highest level entity in this design. It will be using the grammar in order to make programming easier for those who wish to use this database management system. At this point the grammar is translated into the Database Manipulation Language (DML), which is the more low level commands that are given to the database engine in order to access it most efficiently. The Database engine then actually manipulates the data structures that are used and executes the relational algebra in order to serve the function the DML has specified. To see an overview of this design refer to the figure below.

![](http://brandon-ellis.net/CSCE315/Project1/Overall%20Diagram%20HLD.png)

###Section 3 - Definition of Low Level Design for each Entity

![](http://brandon-ellis.net/CSCE315/Project1/Diagram%20for%20Application.png)

Our implementation of the car dealership database involves 4 entities and 2 relations. The 4 entities are Employee, Customer, Car, and orders and each have important meaning to the dealership. The sale relationship is the most important to our database model, as a retailer the dealership must keep close records of the transactions that take place. The Order placed has a specific Order ID and the financing rate at which the customer is paying for the specific vehicle and is connected to the Employee who sold it so that their commissions can be properly calculated and they have multiple attributes which represent their value to the company and how their salary could be calculated. The customer who purchases the car has records of which cars they have purchased from the dealership and how much they have paid. Finally there is the car which has information on its make, model, year, and color. There is an additional relation between the customer and the car so that if the customer brings it in for maintenance the mechanics can directly access the car’s file without bothering with the order.

![](http://brandon-ellis.net/CSCE315/Project1/Parser.png)

![](http://brandon-ellis.net/CSCE315/Project1/DML%20diagram.png)

The main data structures we will be using to implement this database will be a tree for parsing commands and a vector of type Table for storing the relations, which inside of that structure is a vector of Records and vector of Attributes. The tree will be working off of the recursive descent parsing method. First the program will be running a set of queries and/or commands. This method allows for multiple recursive steps all within one command. The tree structure in this figures above show the general idea of the tree. If we have a recursive definition we simply keep building that tree. This does not mean we will be actually building the data structure of a tree but the program will run these commands in a tree fashion, finding the lowest child to calculate and move its way back up in the tree.

In implementing the data structure for storing data, at the start of the engine empty vectors will be created and ready to store data. The way that we structured the vectors (described in section 1) allows us to hold multiple Tables with multiple Records. The use of vectors allows us to dynamically add more and more information. The primary keys will be stored inside of the vector<Attribute> and will have a boolean flag for whether or not that attribute is a key or not.

Data will be written to a file which will maintain database persistency every time a new entry is made or a current entry is altered. The file will be parsed and only the new information will be written instead of dumping the entire vector of Table type to save run time. To attempt at this way of saving data we will store updated or newly created data inside of a queue as well as inside of the database and simply only rewrite the data that needs to be re-written. The data will be formatted in such a way that it can be easily loaded into the vectors upon database startup. The line will represent the row in the table and there will be one space between each attribute (column). Each table will have its own file so that they can be stored in formats that are the easiest to interface with for that specific relation.

For parsing the input we are going to use the approach of string streams function peek() which peeks at the next character and we will simply be checking for characters or symbols ( *, +, =, etc) when needed. After we get words and symbols created we will have to make sure that the characters read in are actual commands or if the symbols match the symbol that is needed for such command. If we detect that there is a problem with the parsed input we will simply state what was wrong with the command and then state that we will ignore that line of command and continue on to the next lines of commands.

###Section 4 - Benefits, Assumptions, Risks/Issues

Choosing to use vector of vectors is one that will not give us the best runtime for the program but is easiest to understand and read after writing all of the code for it. Some assumptions for this program would be that we will never store too much information that the program would crash because it will run out of memory. Since we know databases are meant for storing large amounts of data a issue we can have is running out of memory, but I believe this depends on what kind of system you are running on. That is why for this implementation we are only opening relations when the user has specified to open it. 

Another risk that we are taking is by writing to the file every time a change is made. We must find a sufficiently fast way to parse the file and edit it so that we do not lose significant performance by all of the disk IO we will be doing.

The benefits to using the recursive descent parsing method is the fact that we can define a command inside of another command and be able to run correctly. The benefits of trees is that they have a log2(n) run time based on an n of how many levels of commands have to be parsed, this is illustrated in diagrams in earlier sections.
