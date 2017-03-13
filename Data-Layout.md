# DATA MODEL

## Concepts
* Collection - A collection is a very basic template building block node. It represents, simply, a collection of objects.
* Locality - A locality can be an apt, a building, neighbourhood, country, planet, etc. It IS A collection of localities.
* Object Type - Represents a blue-print for an object. Can inherit from a parent object type. It has a name, an id, a parent type and a list of attribute types. Can be global or belong to a collection.
* Attribute Type - Represents the blue-print for an attribute.
* Object - Instance of an object type. Could be a playground, a computer, a laundry room, etc.
* Attribute - a name, value pair corresponding to an attribute type. Belongs to a collection.
* Role - Consists of a list of users and connections to Objects, thereby giving the list of users access to objects. Ex. Administrator of a building, super of a building, worker in a building.

