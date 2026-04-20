function calculateDifference(a, b) {
    return a - b;
}


function isOdd(num) {
    return num % 2 !== 0;
}


function findMin(arr) {
    return Math.min(...arr);
}


function filterEvenNumbers(arr) {
    return arr.filter(num => num % 2 === 0);
}


function sortArrayDescending(arr) {
    return [...arr].sort((a, b) => b - a);
}


function lowercaseFirstLetter(str) {
    return str.charAt(0).toLowerCase() + str.slice(1);
}


function findAverage(arr) {
    let sum = arr.reduce((acc, num) => acc + num, 0);
    return sum / arr.length;
}


function isLeapYear(year) {
    return (year % 4 === 0 && year % 100 !== 0) || (year % 400 === 0);
}



console.log("Difference:", calculateDifference(10, 4));

console.log("Is Odd:", isOdd(7));
console.log("Is Odd:", isOdd(8));

console.log("Minimum:", findMin([5, 2, 9, 1, 7]));

console.log("Even Numbers:", filterEvenNumbers([1, 2, 3, 4, 5, 6]));

console.log("Sorted Desc:", sortArrayDescending([3, 1, 8, 2]));

console.log("Lowercase First Letter:", lowercaseFirstLetter("Hello"));

console.log("Average:", findAverage([10, 20, 30]));

console.log("Leap Year:", isLeapYear(2024));
console.log("Leap Year:", isLeapYear(2023));
