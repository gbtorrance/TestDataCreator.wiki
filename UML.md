The following class diagrams represent some core parts of the *TestDataCreator* system.

Some details have been left out avoid unnecessarily cluttering the diagrams and to make sure that the main concepts are conveyed.

---

####Model

![Model](images/model.jpeg)

In this diagram, take a look, in partifcular, at `ModelDef` and `ModelInst`. A *Model* is a hierarchical representation of a particular *Schema* beginning at a particular root element. 

`ModelDef` -- short for *Model Definition* -- is a representation of a *Model* that only contains one instance of every Element, regardless of whether or not the Element can occur multiple times. (This *Model* is represented visually in a *Customizer* spreadsheet.)

`ModelInst` -- short for *Model Instance* -- is a representation of a *Model* that contains multiple instances of repeating Elements (up to configured limits for each Element). Each `NodeInst` refers back to the corresponding `NodeDef` of the `ModelDef`. (This *Model* is represented visually in a *Book* spreadsheet.)

---

####Book

![Book](images/book.jpeg)
