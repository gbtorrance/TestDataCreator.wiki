The following class diagrams represent some core parts of the *TestDataCreator* system.

Some details have been left out to avoid unnecessarily cluttering the diagrams and to make sure that the main concepts are conveyed.

---

### Model

![Model](images/model.jpeg)

A *Model* is a hierarchical representation of a particular XML `Schema` beginning at a particular root Element. 

`ModelDef` -- short for *Model Definition* -- is a representation of a *Model* that only contains one `NodeDef` node for every Element, regardless of whether or not the Element can occur multiple times. (This type of *Model* is represented visually in a *Customizer* spreadsheet.)

`ModelInst` -- short for *Model Instance* -- is a representation of a *Model* that contains multiple `NodeInst` nodes for repeating Elements (up to configured limits for each Element). Each `NodeInst` refers back to the corresponding `NodeDef` of the `ModelDef`. (This type of *Model* is represented visually in a *Book* spreadsheet.)

---

### Book

![Book](images/book.jpeg)

A `Book` (think spreadsheet) has one or more `Page`s (think worksheet within a spreadsheet).

Each `Page` is based on a particular `ModelInst`, which allows for a hierarchical representation of an XML Schema to be displayed down the left-hand side of the `Page`.

Each `Book` has one or more `TestSet`s. Each `TestSet` has one or more `TestCase`s. And each `TestCase` has one or more `TestDoc`s. (A *Test Doc* is analogous to an XML document. A *Test Case*, when generated, can contain multiple XML documents of different types, if necessary.)

Each `TestDoc` is associated with a `Page` and, therefore, a `ModelInst`. (The actual values of a particular `TestDoc` are stored in a W3C DOM `Document`.)