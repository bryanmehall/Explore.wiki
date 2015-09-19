An object is a piece of information that represents a concept. Objects contain attributes and the best way to see how this works is to look at a few examples of what an object can be.
In the most literal sense, an object is something that we can physically interact with. For example, in the mock up of the user interface the spring is an object. The spring object represents the concept of a mathematical model that behaves similarly to a physical spring. This spring has several important attributes. One of these attributes is its _physical connections_. It is connected on one side to the mass (another object) and on the other side to the wall (yet another object). Two other important attributes of the spring object are its _pulling force_ and its _length_. The value of its _length_ attribute is calculated based off of the _position_ attributes of the wall object and the mass object. The spring's _pulling force_ can then be found from the length value. All of these attributes are dynamically updated, so when one value changes the result is propagated to all other objects that depend on that value. All of these objects and their attributes are a bit confusing at first so it helps to visualize them with a diagram. 
#Structure
##Attributes
##Primitives
The objects lowest in the hierarchy need to connect with javascript so they can be stored and manipulated by the user. Primitives are parts of a Functional Reactive Programming event stream so when a primitive is updated, the changes are propagated to any dependent primitives. Let's look at what a primitive consists of then a few examples:
* element: A javascript object containing the value of the primitive. 
For example, a primitive for the number object (IEEE-754 64-bit) has an element which is a javascript number.
* initialization function: a javascript function that initializes the primitive. This sets up all dependencies by 'subscribing' to the event stream of all parent primitives. This is how updates are propagated. 
* integer primitive
* text primitive
* addition primitive
#Linking
#Saving