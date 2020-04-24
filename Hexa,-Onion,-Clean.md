General:
* concerns have a layer each
* domain is inside
** do not known about implementation detail of other layers thanks to inversion of control
** paradigm agnostic: you can implement the domain the way you want (procedural, rich/anemic model)
* infrastructure is outside 
** persistence & communication with other app
** can be splitted into 
*** interaction with driver : client's code, the one using our app
*** interaction from drivee to outside app: the one we use to fulfill client's need 

Hexagonal (2005):
* [https://blog.octo.com/en/hexagonal-architecture-three-principles-and-an-implementation-example/ reference]
* layers:
** domain is called "domain"
* infrastructure is split into
** driver interaction, called application service
** drivee interaction, called infrastructure

Onion (2008):
* [https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/ reference]

Clean (2012) :
* [https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html reference]
