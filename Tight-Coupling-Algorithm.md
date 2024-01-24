The general idea of this algorithm is to make sure that there are not too many relationships between classes. It will check two different things: 
1) the overall number of hasA and dependency relationships between the classes (it will compare the max number of these relations to the actual number of relations and a % value specified by the user)
2) any circular relationship arrows between a pair of classes and suggest some editing here

Some of the methods of this class are in another class used to generate the dependencies. To make tight coupling understandable, I will detail these methods here simply to generate all the dependencies (the reason for this is that the PlantUML generation also uses these methods which and I do not want to duplicate the code in the project). You may assume that any methods regarding the generation of the HasA and Dependency relationship mappings are done in this separate class. 

Tight Coupling

Overall performCheck() idea
- input:
    1. ClassNodes of the project
- output:
    1. List of Strings that returns if overall tight coupling is present and each circular dependency detected
- algorithm:SS
  1. For every single class, call the following methods: addDependencies(), addHasA, and count the total number of classes
  2. Then check tight overall coupling - for this, a scanner asking for user input will be created to get what % of the relationships of the max existing counts as high coupling
  3. Then check circular hasA relationships
- all the data needed for the computation:
  1. hasA relationships between classes
  2. dependency relationships between classes

To add all dependencies: 
- input:
    1. ClassNode given
- output:
    1. No output, just adds all dependencies to the private field 
- algorithm:SS
  1. For every method in the class, find the a) main dependencies (which are parameters to methods) and the b) hidden dependencies (objects are created implicitedly)
  2. For a), loop through all the arguments of the method, and if it is a non-common object type, then add this class and that type to the dependency map
  3. For b), loop through all the method calls of the method, and search and parse for <init> - where a new object is being created. If this type is not a common type, then also add it to the dependency map
- all the data needed for the computation:
  1. All methods of the class, and for each one, its arguments and other method calls

To add all HasA relationships:
- input:
    1. ClassNode given
- output:
    1. No output, just adds all hasA to the private field 
- algorithm:SS
  1. For every field in the class, iterate through each field
  2. If it is not a common object type, then add it to the map
- all the data needed for the computation:
  1. All methods of the class, and for each one, its fields

To check overall tight coupling:
- input:
    1. number of classes
- output:
    1. No output, just adds a String to the return string if tight coupling is detected
- algorithm:SS
  1. Calculate the max number of hasA and dependencies given the number of classes
  2. Count all the actual hasA and dependencies in the maps
  3. Given the input value from the user, calculate the actual number of relations allowed 
  4. If the calculated number is less than the actual number, then add to the string value a message displaying tight overall coupling. 
- all the data needed for the computation:
  1. all the hasA and dependencies mapped out

To check for circular relationships:
- input:
    1. N/A - only needs data
- output:
    1. No output, just adds a String to the return List for each circular dependency detected.
- algorithm:SS
  1. For each key in the hasA map, get the list of classes it depends on.
  2. For each class it depends on, look in the map and check if this class key exists in the map as well.
  3. If the value exists in the map as well, and the list of classes this value depends on has this same key value, then we have a circular dependency and add it to the String return value.
- all the data needed for the computation:
  1. all the hasA relationships mapped out