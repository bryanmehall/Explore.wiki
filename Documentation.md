# App
##Structure
##Methods
* synchronous create object
* asynchronous create object
* serialize object
* select object
* deselect object

#Object
## Structure
###Primitives
The objects lowest in the hierarchy need to connect with javascript so they can be stored and manipulated by the user. Primitives are parts of a Functional Reactive Programming event stream so when a primitive is updated, the changes are propagated to any dependent primitives. Let's look at what a primitive consists of then a few examples:
* element: A javascript object containing the value of the primitive. 
For example, a primitive for the number object (IEEE-754 64-bit) has an element which is a javascript number.
* initialization function: a javascript function that initializes the primitive. This sets up all dependencies by 'subscribing' to the event stream of all parent primitives. This is how updates are propagated. 
* integer primitive
* text primitive
* addition primitive

###Attributes
###Serialization

## Methods
* replace object
* delete object
* add attribute
* extend attribute
* set attribute to value


#Primitives
##Primitive Structure

##List of Primitives




