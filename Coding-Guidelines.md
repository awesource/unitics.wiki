##Introduction

Coding guidelines/conventions are a set of guidelines for a specific programming language that recommend programming style, practices, and methods for each aspect of a program written in that language. These conventions usually cover file organization, indentation, comments, declarations, statements, white space, naming conventions, programming practices, programming principles, programming rules of thumb, architectural best practices, etc. These are guidelines for software structural quality. Software programmers are highly recommended to follow these guidelines to help improve the readability of their source code and make software maintenance easier. Coding conventions are only applicable to the human maintainers and peer reviewers of a software project. Conventions may be formalized in a documented set of rules that an entire team or company follows, or may be as informal as the habitual coding practices of an individual. Coding conventions are not enforced by compilers.

You can read more [here](https://en.wikipedia.org/wiki/Coding_conventions).

##General Guidelines

####Files and Folders

These conventions may not be applicable in languages that have strong opinions on how files and folders should be named, like Java.

Use camel casing for file names, except files containing classes, in which case the files should have identical casing as the class name (usually pascal casing).

Where possible, let the name of the file hint on the content of the file. For instance:
* Files containing controllers could be named *{file-name}*.controllers.*{extension}*, like *app.controllers.js*.
Similarly, you could have *app.config.json*.

Folder names should be in lowercase

####Whitespace

Set your editor's tab to equal four (4) spaces.

##Language-Specific Guidelines

For JavaScript, see [Coding Guidelines JavaScript](https://github.com/awesource/unitics/wiki/Coding-Guidelines-JavaScript).

For PHP, see [Coding Guidelines PHP](https://github.com/awesource/unitics/wiki/Coding-Guidelines---PHP).