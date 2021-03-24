**a. Description about the ICP**
     Create our own ontology using the Protege tool. Protégé’s plug-in architecture can be adapted to build both simple and complex ontology-based applications. It provides a graphic user interface to define ontologies.

**b. Objective**
   The main objective of this ICP is to create an Ontology and display the result.

**c. Design Implementation**


Entities -> Select the entities tab and then select the Thing class. 'Thing' is the root class for all OWL ontologies and it cannot be deleted in Protégé. The entities tab is split into two halves. The left-hand side provides a suite of panels for selecting various entities in our ontology. When a particular entity has selected the panels on the right-hand side display information about that entity. The entities panel is context-specific, so if we have a class selected (like Thing) then the panels on the right are aimed at editing classes.

![](https://github.com/Nithin46/ICP7/blob/main/Documents/Classes.png)

Then created Object properties like below.

![](https://github.com/Nithin46/ICP7/blob/main/Documents/ObjectProp.png)


Then created Data properties

![](https://github.com/Nithin46/ICP7/blob/main/Documents/DataProp.png)

Final ontology using the steps mentioned above.

![](https://github.com/Nithin46/ICP7/blob/main/Documents/Ontology1.png)


**The Entities are** Person, Gender, Ethnicity, Male, Son, Father, Uncle, Husband, Brother, Female, Daughter, Aunt, Wife, Sister, Mother

**Predicates ->Relation between instances.**
 hasGender, hasSibling, hasSister, hasBrother, hasParent, hasMother, hasFather, hasChild, hasSon, hasFather

**Triples -> Subject, Predicate, Object**
 (Person, hasSon, Nithin)

**Conclusion** 

**i. What you have learned from the ICP**
  
In this ICP, I had learned how to create an ontology using the Protege tool and displaying the result on the web.

[Github](https://github.com/Nithin46/ICP7)
