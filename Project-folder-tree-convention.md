For the folder tree, we'll use the atomic design methodology.
Also, we musn't have any static content in the code, every content must come from an api or a JSON file. Even stylesheets.
Each components must use props to display content.
We must use .css files less as possible,it's better use the styling library

Here is a good explanation of what's atomic design:
https://atomicdesign.bradfrost.com/chapter-2
We will juste avoid the "template" part, because, we don't need it if we have no static content.

Src

 ↪ Pages

 ↪ Organisms

 ↪ Molecules

 ↪ Atoms

 ↪ Datas

 ↪ Functions

Atoms:
This is an element like a text or a title, an icon etc...

Molecules:
Something that is composed from multiple atoms, like a button can be composed with a text and an icon.

Organisms:
it's a section composed with Molecules and Atoms, like a navbar can be composed with a button, A title etc...

Pages:
This is the final result of the combination of multiple Organisms

Datas:
The folder that contain all the content of the app in .JSON file or the api calls

Functions: All the functions used in the project must be in this folder, every function have his own file 
EX: addItem.js for the addItem() function.

The advantage of this methodology is that is make the app really scalable and the components reusable and highly customisable.

