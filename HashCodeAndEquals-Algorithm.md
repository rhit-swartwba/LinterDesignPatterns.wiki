HashCode && Equals Check

The main idea of the algorithm is to go through each class, and for each class's methods, we ensure that if one method name of 'equals' or 'hashCode' is present, then the other method is also present. Otherwise we return an error.

Perform Check Method
  - input:
    1. All ClassNodes
  - output:
    1. List of Strings - for every class that violates the check, there will be a string message for "this class violated the check and is missing ___ method"
  - algorithm
  - 1. Iterate through all the classes
    2. Call violatesHashcodeAndEquals Method with a boolean array for each class, which will perform step 3
    3. For each method of the class, loop through each one and check the names; setting the boolean arr values if the 'equals' or 'hashcode' is present or not (this is the violatesHashCodeAndEquals method - it is so simple it is detailed here)
    3. If the class violates this rule, look at the edited boolean array and if something is incorrect, add a string with stating the missing method to the returning value List
    4. Return this final arraylist
- all the data needed for the computation:
    1. All MethodNames for each class