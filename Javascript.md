Javascript is used in the project to parse the response from Marvel.

This line converts a json object to a javascript object
var jsonResponse = JSON.parse(data);

Results is the name of the nested json object returned from the Marvel API. A partial view of this object looks like this:
data:{
    results:[{id:, name:, description:...

So to access the description of the hero, which is what I want to return to the user, I use the following
var description = results[0].description;
console.log(results[0].description);

Accessing JSON objects

The onreadystatechange property specifies a function to be executed every time the status of the XMLHttpRequest object changes:
Http.onreadystatechange = (e) => {
[[Troubleshooting]]