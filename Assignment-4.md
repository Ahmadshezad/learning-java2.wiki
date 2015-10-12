
Abstract and interface classes

Abstract class:
                        A class which contains the abstract keyword in its declaration is known as abstract class.
The abstract class, in the context of Java, is a super class that cannot be instantiated and is used to state or define general characteristics. The abstract class is declared using the keyword abstract. The abstract class states the class characteristics and methods for implementation, thus defining a whole interface.
The general syntax of abstract class:

    Public class abstract student {

         Create methods   //

          Statement here //
                            
         }


Interface class:


                         The interface in Java programming language is an abstract type that is used to specify an interface (in the generic sense of the term) that classes must implement. Interfaces are declared using the interface keyword, and may only contain method signature and constant declarations (variable declarations that are declared to be both static and final).
Any methods not implement in the interface class. Just create the definition in the interface class.

        Syntax of interface:

 Public class deer Int implement animal {
 
                   Public void eat () {

                        System.out.println (deer eats);
         }


Public void travel () {

                        System.out.println (deer travel);
} 
  Public void noOfLegs () {

                       Return 0;
         }


Public static void main (String args[] {

 DeerInt m = new DeerInt ();

               m.eat ();

                      m.travel ();

                  }
}


Difference between abstract and interface:
                          
                              Understanding the differences between an abstract class and an interface is essential. An interface only has method declarations or abstract methods and constant data members, while an abstract class may have abstract methods, member variables and concrete methods. Because Java only supports single inheritance, a class can implement several interfaces but can extend only one abstract class




 

 



