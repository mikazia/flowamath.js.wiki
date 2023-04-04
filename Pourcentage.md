const InitMath  = require('flowamath');
const math = new InitMath();
let score = premier nombre;
let totalQuestions = deuxième nombre;

let percentage = math.calculatePercentage(score, totalQuestions);

console.log(`Votre pourcentage est de ${percentage}%`);