This will detail the check algorithms for the A Feature to ensure that decorator pattern was implemented well. To reduce code duplication, the extra checks here are in the decorator pattern class that just detects the pattern as well.

There are 3 main checks performed. 

1) Check to make sure there is an abstract decorating class between the main class that is being decorated and the smallest class. 

This will be done during the main algorithm checking for decorator pattern to reduce code duplication (see the other decorator pattern wiki page document). 
The change for this check is that if the loop only runs once, which means that the class has a field of its direct superclass that it inherits from.
A counter variable will be used to check this, and this means we are missing an intermediate abstract type for the decorator subclasses that is highly recommended.

2) The next check is to ensure that there is a method in the base decorating class that calls itself. We are going to assume that this is not a recursive class because it should has already been detected as a decorator pattern.

- input:
    1. ClassNode 
- output:
    1. N/A Just adding to the String List to return if there is a check violation
- algorithm:SS
  1. for each method in the class, all the method calls of a class will be looked at
  2. if any of the method calls match the same name as the method, this means that we have found the method that calls itself. Add it to the string return.
  3. otherwise, if we have not found any method that is correct and it is not the abstract decorating class below it, add this violating constraint to the string return.
- all the data needed for the computation:
    1. All the methods of the class
    2. All the methods that the method is calling 
  
3) The last check will deal with finding the core classes of the decorator pattern. It is often easy to forgot to create a core when making the decorator, especially when the core can be some small class that hardly haves a purpose at times.

findAndCheckCores()

- input:
    1. NA - just uses data in the decorator pattern setup
- output:
    1. N/A Just adding to the String List to return if there is a check violation
- algorithm:SS
  1. for each class, iterate through all the abstract classes being decoratored
  2. if the class is not in the list of decorating classes of that main abstract class and its super class is the same type of main abstract class, this means that it is a core, and add that core found message.
  3. if no cores are detected for any of the abstract classes being decorated, add the no cores detected message and suggestion
- all the data needed for the computation:
    1. All the classes
    2. All the decorator patterns found 
