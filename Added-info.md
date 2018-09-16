Welcome to the FoofDemo wiki!
https://stackoverflow.com/questions/49215358/checking-for-duplicate-strings-in-javascript-array
functtion to check for duplicates

let strArray = [ "q", "w", "w", "e", "i", "u", "r"];

let findDuplicates = (arr) => arr.filter((item, index) => arr.indexOf(item) != index)

console.log(findDuplicates(strArray))