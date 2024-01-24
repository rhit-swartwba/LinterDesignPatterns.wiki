# **Architecture Drivers**

## Design Purpose 
Our project cycle will take place during development. We are developing a new system from scratch (greenfield) on a mature domain that has been explored and studied extensively before. 

## Quality Attribute 
Useability is the most important aspect of our project. Supportability is also another aspect that will be an important attribute. Being able to make the design flexible to support different IDE's or be easily extended upon as an application will be important.

## Primary Functionality 
The primary functionality lets users analyze a Java file for style, design principles, and design patterns. The user will select Java files to be analyzed using a file explorer shown by the program. The program will search the files provided for predefined style and principal violations and also check whether or not design patterns are being used. 

## Architectural Concerns 
The allocation of modules to developers needing to work together as one program. Ease of use for the users to use the program is another concern. 

## Constraints 
We must use ASM as a means of reading and parsing through the Java file provided by the user. The code file provided to the program must be written in Java. UI is necessary to communicate results of the program with the user. The implementation should not be specific to any one IDE and should be able to be used on a variety of systems. We also have a hard deadline to have the project completed by, November 15, 2023 at 6:00 a.m.

# **Reference Architecture**

We will use the Rich Client Reference Architecture. We chose this because we are not designing something that will be used as a website or mobile application. Our application will not interface with the internet, so using Rich Client Reference Architecture is the most relevant to the scope of our project. The Rich Client Reference Architecture is the most basic extension of the three-layer architecture. The presentation layer will work within the command line console. The business layer is the core of the ASM project and the actual parsing of the Java file. The data source layer consists of the actual ASM component that is reading the Java class file. The local data source that the data source layers uses is just the Java class file that the user provides. We should not need to use any external data sources for the scope of this project. 


