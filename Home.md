# Welcome to the Javascript-object-and-primitive-strings- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-truthiness-undefined-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-comparison-equal-operators-/wiki)
***

Javascript has five [**types**](https://www.w3schools.com/js/js_datatypes.asp) of primitive values and these are  _**boolean**_, _**number**_, _**string**_, _**null**_ and _**undefined**_. Beside those five there is also the type called _**object**_.

Even though the _**typeof**_ operator reports type _**object**_ for the type _**null**_, it is defined by [ECMA standards](http://www.ecma-international.org/ecma-262/5.1/#sec-8.2) as an own type.

Javascript allows to create a _**string**_ object which can be concatenated with other _**string**_ values.
Extracting a specific character from the object is also possible.

One important thing to note is that a _**string object**_ is never equal to another _**string object**_ even though they have the same value.
It is only equal to itself.

A primitive _**string**_ has similar _**object**_ features like calling methods or extracting properties. 

It is possible to assign properties to objects but not to primitives and so
it seems that the only advantage of objects over primitives is to assign properties.

## Content 
The user interaction part after setting some input values should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No Image found!](https://github.com/Incrementis/Javascript-object-and-primitive-strings-/blob/master/wiki_images/Figure1.jpg)

The items in the picture above have the following meaning:

1. In "_Strings_" the user sets a _**string**_ value for the object and one for the primitive. Both are used in "_Operations_" and "_Watch Out!_". 

2. In "Operations" primitive and object _**string**_ are concatenated and a character is extracted from the object by inputing the position. Also [_**toUpperCase**_](https://www.w3schools.com/jsref/jsref_toUpperCase.asp) method is used on the primitive one.

3. "_Watch Out!_" shows for one, the type of both strings and second the [truthiness](https://github.com/Incrementis/Javascript-truthiness-undefined-/wiki) of two _**string**_ objects with the same string value. 


The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "_**index.html**_". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.

