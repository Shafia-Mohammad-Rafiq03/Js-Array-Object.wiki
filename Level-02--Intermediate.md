# Students' Names and Hobbies Data

Students' Names and Hobbies Data

  Given an array of students:

 `````
let students = [
    {
        name: "Amna",
        hobbies: ["eating", "cooking"]
    },
    {
        name: "Daniyal",
        hobbies: ["arts", "shopping"]
    },
    {
        name: "Fahad",
        hobbies: ["coding", "cooking"]
    },
    {
        name: "Hajra",
        hobbies: ["sleep", "reading"]
    }
];
`````
Print the following to the console:

## Console Output:

Hobbies of Amna
1. eating
2. cooking

Hobbies of Daniyal
1. arts
2. shopping

Hobbies of Fahad
1. coding
2. cooking

Hobbies of Hajra
1. sleep
2. reading

## Answer:

````
for(i=0; i<students.length; i++){
    console.log("Hobbies of" +students[i].name);
    console.log("1." + students[i].hobbies[0]);
    console.log("2." + students[i].hobbies[1]);
}
````