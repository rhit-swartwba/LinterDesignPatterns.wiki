The overall check for the decorator pattern is to ensure that a subclass has a field and extends a superclass. The tricky thing about this check is that the immediate superclass might not be the class that is being decorated (there can and it is good practice to have an abstract class for decorating objects for each one). Therefore, we have to pass a list of fields from the subclasses up for each class to check and compare itself to the current superclass.

Decorator Pattern
- input:
    1. ClassNode list for each class
- output:
    1. String to return if we are using decorator pattern or not
- algorithm:SS
  1. for each class, we will first check if it follows the decorator pattern
  2. if it does, then the information about the subclasses that decorate the superclass will be printed
- all the data needed for the computation:
    1. Superclass for each subclass until reach Object class or changes to a superclass not of 
        one of the expected types
    2. List of field types that are in the subclasses and current classes

Follows decorator pattern check
- input:
    1. ClassNode
- output:
    1. boolean if the class follows decorator pattern or not
- algorithm:SS
  1. while the superclass name is not "Object" -> there is a superclass
  2. add all the field types of the class to the list of field types
  3. for each field type, if it matches the superclass type, then we have found the class that the lowest class decorates and a decorator pattern has been detected; return true and add the correct message to the list
  4. Else, we will go through the list of all class models and compare it to the supername; if we find one that matches, we will set the current class to the superclass and loop back up
  5. If the superclass is not changed, it means that we need to also break from the loop because we are not checking one of the classes we are given and return false
- all the data needed for the computation:
    1. Superclass for each subclass until reach Object class or changes to a superclass not of 
        one of the expected types
    2. List of field types that are in the subclasses and current classes

