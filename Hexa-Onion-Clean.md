## Pre-requisites 

List:

-   dependency
-   program to interfaces, not to implementation (not OOP interface)
-   dependency inversion
 
[WP](https://en.wikipedia.org/wiki/Inversion_of_control#cite_note-robertmartin-8)

> In an article by Robert C. Martin, the dependency inversion principle and abstraction by layering come together. His reason to use the term "inversion" is in comparison  
with traditional software development methods. He describes the uncoupling of services by the abstraction of layers when he is talking about dependency inversion. The principle is used to find out where system borders are in the design of the abstraction layers.

Can you do DI in procedural language ? Which language does not implement DI ? 

## General

Lists:

-   concerns have a layer each
-   domain is inside
    -   do not known about implementation detail of other layers thanks
        to inversion of control
    -   paradigm agnostic: you can implement the domain the way you want
        (procedural, rich/anemic model)
-   infrastructure is outside
    -   persistence & communication with other app
    -   can be splitted into
        -   interaction with driver : client\'s code, the one using our
            app
        -   interaction from drivee to outside app: the one we use to
            fulfill client\'s need

## Hexagonal (2005) 

List:

-   [reference](https://blog.octo.com/en/hexagonal-architecture-three-principles-and-an-implementation-example/)
-   layers:
    -   domain is called "domain\
-   infrastructure is split into
    -   driver interaction, called application service
    -   drivee interaction, called infrastructure

## Onion (2008) 

List:

-   [reference](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)

## Clean (2012) 

List:

-  [original blogpost](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
-  [Where to check for security ?](https://medium.com/unil-ci-software-engineering/securing-use-cases-in-clean-architecture-7f39d07b8ed2)
-  [DIP and presenter](https://medium.com/unil-ci-software-engineering/enchilada-pattern-by-uncle-bob-0e5fb6b3c5a8)
-  [Exceptional cases](https://medium.com/unil-ci-software-engineering/common-pitfalls-when-implementing-use-cases-in-clean-architecture-6e4bbb1cec5e)
