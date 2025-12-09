# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

### Question 1
this throws a reference error because let is being used inside of the block scope instead of outside of it while if is being used outside of the blockscope instead of inside it to fix this error i would recommend switching the two, making let outside the scope and if inside the scope.

### Question 2
Because you changed the key "name" in the object "bestPlayer", it's value will change and the output or what it will log to the console will be "Michael Jordan" because theGoat and bestPlayer has the same location in memory so they share the same value

### Question 3
I believe this will log both Laisha and Paul with the following text "is the hardest working person in the room" because we are logging the original theHustler function with Laisha and then we are logging the shoutOut function which contains Paul.

### Question 4
The purpose of rest parameters is to access an array if you dont know its values. 
To turn a parameter into a rest parameter you put three periods and the last parameter into parameters. (...example)

const sum = (...numbers) => {
  let total = 0;
  for (let i = 0; i < numbers.length; i++) {
    total += numbers[i];
  }
  return total;
}

sum(1, 2, 10); // 13
sum(5); // 5
sum(100, 200, 800, 1, 1, 1); // 1103
### Question 5

scope is a block of code within {} referencing variables



### Question 6


### Question 7
fruits will remain with the same values because we made a copy of it while fruitsMinusOne will remove dates because we are using .pop for this new array.

### Question 8
i would use objects because i can give the single item various data components like name, weight, price. I would use an array for the entire cart because an array can hold various objects.

const shoppingCart = [
  {
    name: "Sunscreen",
    weight: 8.0
    price: 79.99,
    quantity: 2
  },
  {
    name: "Broccoli",
    weight: 0.78
    price: 4.99,
    quantity: 5
  },
  {
    name: "Iron",
    weight: 5.0
    price: 45.00,
    quantity: 1
  }
];
