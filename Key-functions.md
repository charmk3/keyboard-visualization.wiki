This page is to remember the thoughts of building key-functions of _Keyboad Visualization_

## Main Logic

Bind one funtion(_press_) to onkeydown event, and another(_unpress_) to onkeyup event. 

In each function, identify the key first, and then call _highLight_ function in _pressed_, call _normalize_ function in _unpressed_.

## Main Functions

- a function to high-light keys(aka. _highLight_ function)
- another function to give keys default looks(aka. _normalize_ function)
- a function to identify the key.(aka _identify_ function)

### Identify function

0. accept _event_ object as argument
0. compare the _event.which_ with unicode, find out which character is the code stand for(For characters, use _fromCharCode_ function to get the key's name. For comma|brackets|quote etc., use a mapping object to store the key's ascii code, then use_fromCharCode_ function to get the key's name. For function keys, use a mapping object to store the key's name)
0. save the character name in a string(_charName_) 
0. use the string as an _id_ property, to get the element object that has that id
0. save the object in a variable(_key_) and return _key_

### highLight function

1. accept an _object_ as argument
1. save _object.className_ property in a variable(_classes_)
1. covert _classes_ string to an array(using _split_ method)
1. find the index of "high-light" in the array and save the index number in the variable _index_(using _indexOf_ method)
1. if _index_ is -1, add "high-light" to the _classes_ array(using _push_ method)
1. covert the _classes_ array to string(using _join_ method)
1. set the _object.className_ property with the value of _classes_

### nomarlize function

1. accept an _object_ as argument
1. save _className_ property in a variable(_classes_)
1. covert _classes_ string to an array(using _split_ method)
1. find the index of "high-light" in the array and save the index nunber in the variable _index_(using _indexOf method)
1. if _index_ is not -1, then delete the item from the array(using _splice_ method)
1. covert the _classes_ array to string(using _join_ method)
1. set the _className_ property with the value of _classes_


## KeyCode Problems

The _event.which || event.keyCode_ property returns code different from _unicode_, as it returns 188 for _comma key_, I have to(learn it from google) create a object which has the returned values of _keyCode_ as keys, and the _unicode_ as values, and use the _keyCode_ to access the value.