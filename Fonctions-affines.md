Pour faire des fonctions affines avec flowamath
Utilisez ce genre de code :
------
// Define coefficients
let a = premier nombre;
let b = deuxième nombre;
let c = troisième nombre;
let solution = math.linearFunction(a, b, c);

// Output the solution
console.log(`The solution of the equation ${a}x + ${b} = ${c} is ${solution}.`);

-----

Bien-sûr avant d'utiliser,
Pensez a installer le package flowamath,
Avec npm i flowamath
Et d'écrire 
"const InitMath  = require('flowamath');
const math = new InitMath();"