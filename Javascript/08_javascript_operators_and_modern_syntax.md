# JavaScript Operators and Modern Syntax

Modern JavaScript (ES6+) introduced cleaner ways to copy data, build strings, set function defaults, and extract values from arrays and objects.

## 1. Spread Operator (`...`)

The spread operator unpacks elements from an array or properties from an object. It is mainly used to copy arrays/objects or merge them without modifying the original data.

### With Arrays

```javascript
const firstInningsRuns = [12, 45, 30];
const secondInningsRuns = [18, 52];

// Combine two arrays into a new array
const allRuns = [...firstInningsRuns, ...secondInningsRuns];
console.log(allRuns); // [12, 45, 30, 18, 52]
```

### With Objects

```javascript
const basePlayer = { name: "Virat", role: "Batsman" };
const updatedPlayer = { ...basePlayer, runs: 82 };

console.log(updatedPlayer); // { name: "Virat", role: "Batsman", runs: 82 }
```

*Note: Spread only creates a shallow copy. If an object has nested objects inside it, those inner references are still shared.*

## 2. Template Literals

Template literals use backticks (`` ` ``) instead of single or double quotes. They allow embedding variables directly inside strings using `${}` and writing multi-line strings without `\n`.

```javascript
const playerName = "Bumrah";
const wickets = 3;

// Old way
const oldSummary = playerName + " took " + wickets + " wickets.";

// Template literal
const newSummary = `${playerName} took ${wickets} wickets.`;
console.log(newSummary);
```

## 3. Default Parameters

Default parameters allow giving a function parameter a fallback value if nothing (or `undefined`) is passed when calling the function.

```javascript
function calculateStrikeRate(runs, balls = 1) {
  return (runs / balls) * 100;
}

console.log(calculateStrikeRate(50, 25)); // 200
console.log(calculateStrikeRate(10));     // 1000 (uses default balls = 1)
```

*Note: Default values only trigger when the argument is `undefined`. If `null` or `0` is passed, JavaScript uses `null` or `0` instead of the default.*

## 4. Destructuring

Destructuring is a shortcut for unpacking values from arrays or properties from objects into separate variables.

### Array Destructuring

Values are extracted based on their index position.

```javascript
const topTeams = ["CSK", "MI", "RCB"];
const [firstPlace, secondPlace] = topTeams;

console.log(firstPlace);  // "CSK"
console.log(secondPlace); // "MI"
```

### Object Destructuring

Properties are extracted by matching their exact key names.

```javascript
const matchDetails = {
  season: 2016,
  winner: "Sunrisers Hyderabad",
  venue: "Bengaluru"
};

const { season, winner } = matchDetails;
console.log(`${winner} won in ${season}`);
```

## 5. Mutable vs Immutable Operations

* **Mutable operations** change the original array or object directly in memory (for example: `.push()`, `.pop()`, `.splice()`, or `player.runs = 50`).
* **Immutable operations** leave the original data untouched and return a new copy with the changes (for example: using `[...arr]`, `{ ...obj }`, `.map()`, or `.filter()`).

```javascript
// Mutable (changes original)
const scores = [10, 20];
scores.push(30);

// Immutable (creates a new array, original stays [10, 20, 30])
const updatedScores = [...scores, 40];
```

Keeping data immutable helps prevent unexpected bugs when multiple functions read the same object or array.