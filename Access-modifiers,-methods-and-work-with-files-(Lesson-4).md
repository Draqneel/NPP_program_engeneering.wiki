# Methods  
*Declaration of methods:*  
````JAVA  
<access modifier> <static/non-static> <data type/void> <name of method> (<data type> argumentOne,<data type> argumentTwo){ 
    return <variable>;
// if method is void, "return" works similary "break" in cycle (without variable) 
}
````  
*Examples*:  
````JAVA  
public String helloAddition(String name){
     return "Hello, " + name;
}  
  
private static void logPrinter(String action, int hours, int minutes){
    System.out.println("LOG: action " + action + " happend in " + hours + ":" + minutes);
}
````
# Access modifiers  
### Public  
Class with public modifier in file *.java* **can be only one**.  
Public variables and methods is visible to **each class in package and outside**.  
### Private  
Private variables and methods is visible **only in current class** *(can't be extended)*.  
### Protected  
Protected variables and methods is private but it *can be extended*.  
### Classes without access modifier (default)  
Default variables and methods is visible **only in current package**. 
# Work with file
You can see info in this project: https://github.com/Draqneel/Java-and-Python-practice/tree/master/WorkWithFileExample/src/ru/ivmiit

