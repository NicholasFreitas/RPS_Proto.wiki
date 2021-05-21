Welcome to the RPS_Proto (Rock Paper Scissors mini project) wiki!

# Rock, Paper, Scissors
The goal of this wiki page is to outline the project conventions and standards.

## Style Guide
* Use pascal casing to name classes, records or structs. `public class DataService`
* Prefix all interfaces with 'I' `IDataService`
* Pascal casing when naming fields, properties, events and local functions
* Private and internal fields should be named using camel casing and an '_' `public string _firstName`
* Use string interpolation
* Use string builder when working with constructed string in loops
* Use implicit typing
* Use explicit instantiation `var vowels = new string[] { "a", "e", "i", "o", "u" };`
* Use try/catch for error handling
* Instantiate class as such `var instance1 = new ExampleClass();`
* LINQ - Use meaningful variable names when doing queries.

## Additional Conventions
* Long declarations should be multi-lined. In general try to keep your code 80-100 long.
* Always include braces.
* Use Parenthesis to make clauses in an expression apparent.

## Comments
* Always on a new line.
* Always complete, grammatical sentences.
* It should explain intent or business logic, NOT just describe what a thing does. DO NOT DO THIS: `//create customer`
