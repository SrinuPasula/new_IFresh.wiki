1. What is in Angular?
Ans: Angular is a development platform, built on TypeScript. As a platform, Angular includes: A component-based framework for building scalable web applications. A collection of well-integrated libraries that cover a wide variety of features, including routing, forms management, client-server communication, and more.
2. What is the difference between AngularJS and Angular?

### AngularJS	

* It is based on MVC architecture
* It uses JavaScript to build the application
* Based on controllers concept
* Not a mobile friendly framework
* Difficulty in SEO friendly application development

### Angular
* This is based on Service/Controller
* Introduced the TypeScript to write the application
* This is a component based UI approach
* Developed considering mobile platform
* Ease to create SEO friendly applications
3.What is TypeScript?
TypeScript is a typed superset of JavaScript created by Microsoft that adds optional types, classes, async/await, and many other features, and compiles to plain JavaScript. Angular built entirely in TypeScript and used as a primary language. You can install it globally as

npm install -g typescript

Let's see a simple example of TypeScript usage,
function greeter(person: string) {
    return "Hello, " + person;
}

let user = "Sudheer";

document.body.innerHTML = greeter(user);
The greeter method allows only string type as argument




