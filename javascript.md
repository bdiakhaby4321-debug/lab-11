1. var vs let vs const

var x = 10;
var x = 20; // allowed

let y = 10;
// let y = 20; // not allowed

const z = 30;
// z = 40; // not allowed

const obj = { name: "Bob" };
obj.name = "Alice"; // allowed

2. Template Literals

const name = "Boubacar";
const score = 95;

const message = `Hello ${name}, your score is ${score}.`;
console.log(message);

3. Spread Operator & Rest Operator

Spread Operator (...)

const numbers = [1,2,3];
const more = [...numbers, 4, 5];
console.log(more);

const person = { name: "Bob", age: 20 };
const clone = { ...person, country: "Senegal" };
console.log(clone);

Rest Operator (...)

function sum(...values){
return values.reduce((a,b) => a+b, 0);
}
console.log(sum(1,2,3,4));

4. Destructuring

// Array destructuring
const coords = [10, 20];
const [x, y] = coords;
console.log(x, y);

// Object destructuring
const user = { name: "Awa", age: 22, country: "SN" };
const { name, country } = user;
console.log(name, country);

Nested destructuring:

const student = {
fullname: { first: "Moussa", last: "Diop" },
grade: "A"
};

const { fullname: { first, last } } = student;
console.log(first, last);

5. Map Data Structure (ES6 Map)
   const map = new Map();
   map.set("name", "Boubacar");
   map.set(1, "number key");

console.log(map.get("name"));
console.log(map.size);

map.forEach((value, key) => {
console.log(key, value);
});

                Documentation Summary

var / let / const

var is function‑scoped and hoisted.

let is block‑scoped and prevents redeclaration.

const is block‑scoped and prevents reassignment.

Template Literals

Allow string interpolation.

Support multi‑line strings.

Useful for building dynamic outputs.

Spread Operator

Expands arrays or objects.

Useful for cloning and merging structures.

Rest Operator

Collects parameters into an array.

Useful in functions with infinite arguments.

Destructuring

Extracts pieces of arrays/objects into variables.

Makes code cleaner.

Supports default values and nested structures.

ES6 Map

Key–value storage.

Keys can be objects.

Keeps insertion order.

Has methods: set, get, delete, has, clear, forEach.
