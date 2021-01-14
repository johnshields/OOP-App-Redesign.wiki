<p align="center">
<img src="https://i.ibb.co/1ndSsC7/OOP-Assessment.jpg">
</p>

<h2 align="center">John Shields - G00348436</h2>

# Redesign Rationale
Beginning the redesign, first changes had to be made to the Alpha class, meaning the other classes need to change to redesign it completely. Starting with making a class called Omega, the methods from the classes Delta, Zeta, and Epsilon were taken and put into the Omega class. These methods had similar functions. Therefore, it was unnecessary to have more than one class managing them. Having this done allowed me to alter the switch statement. Now all the days could now be put into one case. This makes it much more simplified. To make this all work, an Interface called AlphaAndOmega was created. This Interface allows the implementation of the methods into the Omega Class. 

With this redesigning in place, the classes Delta, Zeta, and Epsilon can be discarded as Omega and AlphaAndOmega are now doing all their work for them. The classes have been reduced from 6 to 4 with one interface and one enumeration. This redesign improves the original design of this application by using design patterns with some refactoring and simplifying.

The following UML diagram shows a suite of classes in the redesign of the application:

<p align="center">
<img src="https://github.com/johnshields/OOP-App-Redesign/blob/main/workings/design.png">
</p>

* The method alpha() returns an instance of Object based on a Status and DayOfWeek.

* Either of the classes Beta and Gamma can handle a Status of Slight, Low or Medium, and many other potential related types can handle similar requests.

* Depending on the DayOfWeek, the remaining enumerations of Status are handled by instances of Omega and an unbounded number of related types. Delta, Zeta, and Epsilon are orchestrated together as Omega to create complex
types.

* Omega uses the interface AlphaAndOmega to implement the methods of Delta, Zeta, and Epsilon.

<h3 align="center">END OF REDESIGN RATIONALE</h3>
