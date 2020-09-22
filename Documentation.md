```javascript
/* ----- Part 1: Making the data ----- */
const bfon = require("./bfon.js").create({
    ignoreWarnings: 0,  // Used in the future to ignore console.logged warnings
    defaultMetas: true  // Default metas are used to specify what the variable is (example: integers, strings, arrays)
});

// bfon.create.Element(meta, name, value);
// create.Element makes a new Element and returns the element (It should be stored in an array)
const data = [
    bfon.create.Element("str", "stringExample", "Hello World!"),
    bfon.create.Element("int", "integerExample", 123),
    bfon.create.Element("obj", "objExample", {name: "Jon", age: 70})
];

// Now we can store our data in a BFON file!

// Note: "ParseData" is used to forge together all the data into a string
bfon.IO.Write("./example.bfon", bfon.IO.ParseData(data));


/* ----- Part 2: Getting the data ----- */

// In order to get the data we can use bfon.IO.Read();
const newData = bfon.IO.Read("./example.bfon");

// bfon.get.Element(data, name);
// get.Element gets the element by searching it's name
const element1 = bfon.get.Element(newData, "stringExample");
const element2 = bfon.get.Element(newData, "integerExample");
const element3 = bfon.get.Element(newData, "objExample");

// (We can now print these to the console!)
console.log(element1);
console.log(element2);
console.log(element3);



/* ----- Part 3: Additional info -----

    There are also Rules and Arrays which behave a bit differently from other elements
*/

// A rule Is something used in the future of BFON to twist and shape the way BFON's compiler works
// A rule can be made with bfon.create.Rule(name, value);
// You can get a rule's value with bfon.get.Rule(data, name);

// Arrays act the same way as in other languages but they need to be made around a specific syntax
/*
    arr myArray = <array>
        myValue1,
        myValue2,
        myValue3,
        [etc..]
    </array>
*/
// (Array values NEED to be put on separate lines and the commas at the end of each value are optional)

// There are also comments and JSON objects (One-line comments work the same way they do in JavaScript)
```