# 🎮 JavaScript Objects (Dictionaries) Practice: 5 Fun Challenges!

Remember: an **object** stores info as **key: value** pairs, and **JSON** is just an object written as text. Time to write the code yourself! 💪

---

## Question 1: 🐶 Build a Pet Profile

**Challenge:** Create an object called `myPet` that stores your pet's name, animal type, and age. (No pet? Invent a cool one, like a dragon! 🐉)

**Step-by-step guide:**

1. Make a variable called `myPet` using `const` or `let`.
2. Use curly braces `{ }` to start your object.
3. Add your first key and value, with a colon between them.
4. Put a comma between each pair.
5. Use `console.log` to print the whole object.

**Bonus:** Add a fourth key for your pet's favorite food!

---

## Question 2: 🦸 Superhero Reader

**Challenge:** Your teacher gives you a hero object with a `name`, a `power`, and a `level`. Print a sentence like: *"Captain Code can do Flying!"*

**Step-by-step guide:**

1. First, make the hero object with those three keys.
2. Remember there are two ways to read a value: dot notation or bracket notation. Try both!
3. Print just the hero's name.
4. Print just the hero's power.
5. Now combine them into one sentence using a template string (the backtick kind!).

**Think about it:** Which way do you like better, dot or bracket?

---

## Question 3: ✏️ Level Up Your Character!

**Challenge:** Make a game character with a `name`, `level: 1`, and `coins: 0`. Then level them up to 2, give them 50 coins, and add a brand new `weapon` key.

**Step-by-step guide:**

1. Create the player object.
2. Change the level by assigning a new value to the key.
3. Change the coins the same way.
4. Add the weapon by assigning to a key that doesn't exist yet.
5. Print the object to see your changes.

**Think about it:** How does JavaScript know whether you're *changing* a key or *adding* one?

---

## Question 4: 🍕 Pizza Menu with Nested Objects

**Challenge:** Build a pizza menu where each pizza is its own object inside the big menu object. Give each pizza a `price` and a `spicy` value (true or false). Then print the price of your spiciest pizza!

**Step-by-step guide:**

1. Make a `menu` object.
2. Inside it, add 3 keys: `cheese`, `pepperoni`, and `veggie`.
3. Make each key's value its own small object with `price` and `spicy`.
4. To reach inside, use two dots in a row: the menu, then the pizza, then the detail.
5. Print the price of one pizza, then check if another is spicy.

**Bonus:** Add a fourth pizza of your own invention! 🍍

---

## Question 5: 🕵️ JSON Detective

**Challenge:** A secret message arrives as JSON **text**: it has an `agent`, a `mission`, and a `danger` level. Turn it into a real object, raise the danger level to 10, then turn it back into text.

**Step-by-step guide:**

1. Create a string that looks like an object, with double quotes around every key and text value. (Wrap the whole thing in single quotes!)
2. Try printing `secretMessage.agent`. What happens? Why doesn't it work yet?
3. Use `JSON.parse()` to turn the text into an object.
4. Now read the mission and change the danger level.
5. Use `JSON.stringify()` to turn it back into text, then print it.

**Remember:**
- `JSON.parse()` = text ➡️ object
- `JSON.stringify()` = object ➡️ text

---
