# Serializable
### what is it?
It is an interface that allows for saving the state of an object to a file. This is essential for a project such as this, where we have so many nested data structures that using a text file becomes unwieldy and incredibly impractical.
### How do we use it?
It is very easy, all that is required every class that is contained in an object implements serializable. For example, we want to save the master list. So ```java
FriendFinderRBTree implements Serializable;
Person implements Serializable;
RedBlackTree implements Serializable;
RedBlackTree.Node<T> implements Serializable;
``
This is required to serialize the FriendFinderRBTree.
### What about The ID?
Since we are running this over git hub, we cannot use the default serial id, since it will give us all a random one and it will not know which class is which! So we must define out one id numbers. This is done by defining the following feild.
```java
private static final long serialVersionUID = SOME_LONG;
```
We must all define the same ID numbers for this to work, this is what I chose
```java
FriendFinderRBtree; //40
Person; //42
RedBlackTree; //43
RedBlackTree.Node; //44
```
With the following Ids, you should be able to read from the ```FriendFinder.ser``` file.
### Where to put the file? Is there anything else
Just be sure the file is in the working directory, there is nothing else that needs to be done.
### How do I clear all data?
Deleting the data contained in the .ser file will delete the data.