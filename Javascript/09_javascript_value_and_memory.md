# JavaScript Concepts – Value and Memory

Understanding how JavaScript stores data in memory helps explain why changing one variable sometimes changes another, and how functions handle primitives versus objects and arrays.

## 1. Primitive vs Non-Primitive Data Types

JavaScript splits data types into two main groups based on how they are stored in memory:

- **Primitive types** (`string`, `number`, `boolean`, `undefined`, `null`, `symbol`, `bigint`) hold a single simple value directly in memory (the stack). They are immutable—you cannot change the value itself, only reassign the variable to a new value.
- **Non-primitive types** (`object`, `array`, `function`) are stored in heap memory, and the variable holds a **reference** (a memory address pointing to that data).

```javascript
// Primitive: copies the actual value
let firstScore = 50;
let secondScore = firstScore;
secondScore = 80;

console.log(firstScore);  // 50 (unchanged)
console.log(secondScore); // 80

// Non-primitive: copies the memory reference
const originalPlayer = { name: "Rohit", runs: 45 };
const copiedPlayer = originalPlayer;
copiedPlayer.runs = 100;

console.log(originalPlayer.runs); // 100 (also changed because both point to the same object)
```

## 2. Pass by Value

When a primitive value is assigned to another variable or passed into a function, JavaScript copies the actual value. Changing the copy does not affect the original variable.

```javascript
function addBonusPoints(currentPoints) {
  currentPoints = currentPoints + 10;
  return currentPoints;
}

let matchPoints = 20;
const updatedPoints = addBonusPoints(matchPoints);

console.log(matchPoints);   // 20 (original stays the same)
console.log(updatedPoints); // 30
```

## 3. Pass by Reference (Reference Sharing and Object Mutation)

Strictly speaking, JavaScript passes a **copy of the reference** when dealing with objects and arrays. Because both variables point to the exact same object in memory, mutating a property through one variable affects the other.

```javascript
const teamA = { name: "MI", wins: 5 };
const teamB = teamA; // Both point to the same memory address

teamB.wins = 6; // Mutates the shared object
console.log(teamA.wins); // 6
```

However, if you reassign the variable to a brand-new object (`teamB = { name: "CSK", wins: 5 }`), `teamB` points to a new memory address and `teamA` stays unchanged.

## 4. Mutable and Immutable Methods

- **Mutable methods** modify the original array or object directly in memory.
  - Array examples: `.push()`, `.pop()`, `.shift()`, `.unshift()`, `.splice()`, `.sort()`, `.reverse()`
  - Object examples: `Object.assign(targetObject, sourceObject)` or directly setting `player.runs = 75`
- **Immutable methods** do not change the original data; they return a brand-new array or object.
  - Array examples: `.map()`, `.filter()`, `.slice()`, `.concat()`, `[...originalArray]`
  - Object examples: `{ ...originalObject }`, `Object.assign({}, originalObject)`

```javascript
const scores = [10, 20, 30];

// Immutable: creates a new array
const doubledScores = scores.map((score) => {
  return score * 2;
});
console.log(scores);        // [10, 20, 30] (untouched)
console.log(doubledScores); // [20, 40, 60]

// Mutable: modifies original array
scores.push(40);
console.log(scores);        // [10, 20, 30, 40]
```

## 5. How Objects and Arrays Are Passed to Functions

When you pass an object or array into a function, the function receives a reference to the original data:

1. **Modifying properties or elements inside the function** mutates the original object or array outside the function.
2. **Reassigning the parameter itself** inside the function only changes the local parameter and leaves the outside variable intact.

```javascript
function updateMatchRecord(matchStats) {
  // 1. Mutates the original object
  matchStats.winner = "RCB";

  // 2. Reassigns only the local parameter (does NOT affect outer variable)
  matchStats = { winner: "KKR" };
}

const finalMatch = { season: 2024, winner: "TBD" };
updateMatchRecord(finalMatch);

console.log(finalMatch.winner); // "RCB"
```

To avoid accidental side effects in functions, clone the array (`[...inputArray]`) or object (`{ ...inputObject }`) before making changes.