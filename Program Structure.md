## *OOP Design patterns*

## *SOLID Principles*
 - Single Responsibility
   - A Class should only have a single responsibility. More intently, a given Class should only have on potential vector for change. 
 - Open/Closed
   - Software entities should be open for extension, but closed for modification. The goal should be that your source code need not be changed to allow for the addition of new features, but rather built from without changing the original.
 - Liskov Subsititution
   - If an object 'S' is a subtype of another object 'T', then any objects of type 'T' should be able to be replaced with objects of type 'S'.
 - Interface Segregation
   - Many client-specific interfaces are better than one general-purpose interface, allowing for no client to need to depend on methods that it does not use. Smaller, more specific interfaces allow for a client to need to only know about methods that are of interest to them.
 - Dependency Inversion
   - The goal of Dependency Inversion is to decouple all reusable bits from one another, both low-level and high-level. More formally:
     - High-level modules should not depend on low-level modules. Both should depend on abstractions.
     - Abstractions should not depend on details. Details should depend on Abstractions.
     - ![](images/DIPLayersPattern.png)
     
## *DRY* (taken further)

@More-Acronym-soup..
@More..
