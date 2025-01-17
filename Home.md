## **Basic Usage**

The **JsBaseClass** library is designed to simplify JavaScript development by providing a robust foundation for building modular and reusable components. This page demonstrates the most basic usage of **JsBaseClass**, starting with a simple example and then expanding to include local class properties.

---

## **1. Minimal Example**

Here’s the most basic example of using **JsBaseClass**. This example initializes the class and logs a message to the console.

#### **JavaScript**
```javascript
class MyApp extends JsBaseClass {
    async handle() {
        // Your initialization code here
        this.console.log('Your code starts here...');
    }

    async onDomContentLoaded() {
        // On DOM content loaded (page load)
        this.console.log('DOM content loaded');
    }
}

window.myApp = new MyApp();
myApp.init();
```

#### **Explanation**
- **`handle` Method**: This is the main entry point for your class. It runs as soon as the class is instantiated and `init` is called. Use this method for initialization code that doesn’t depend on the DOM being fully loaded.
  
- **`onDomContentLoaded` Method**: This method is automatically triggered when the `DOMContentLoaded` event fires, meaning the DOM is fully loaded and ready for manipulation. Use this method for code that depends on the DOM, such as selecting elements or binding events.

- **`this.console`**: The built-in logging system provides color-coded logs for better readability, making it easier to debug and track the flow of your application.

- **Initialization**: The class is instantiated and initialized using `window.myApp = new MyApp(); myApp.init();`. This ensures that both the `handle` and `onDomContentLoaded` methods are properly set up and executed at the right time.

---

By separating initialization logic (`handle`) from DOM-dependent logic (`onDomContentLoaded`), you ensure that your code runs efficiently and avoids errors caused by accessing elements before they are available. 🚀

---

### **2. Example with Local Class Properties**

In this example, we expand the basic usage to include local class properties. These properties can be used to store data or state specific to the class instance.

#### **JavaScript**
```javascript
class MyApp extends JsBaseClass {
    constructor() {
        super();
        // Define local properties
        this.counter = 0;
        this.user = {
            name: 'MarceloXP',
            role: 'Developer',
        };
    }

    async handle() {
        // Access and modify local properties
        this.console.log(`Initial Counter: ${this.counter}`);
        this.incrementCounter();

        this.console.log(`User Info: ${this.user.name} (${this.user.role})`);
        this.updateUserRole('Admin');
    }

    incrementCounter() {
        this.counter += 1;
        this.console.log(`Counter incremented to: ${this.counter}`);
    }

    updateUserRole(newRole) {
        this.user.role = newRole;
        this.console.log(`User role updated to: ${this.user.role}`);
    }
}

// Initialize the app
window.myApp = new MyApp();
myApp.init();
```

#### **Explanation**
- **Local Properties**: The `counter` and `user` properties are defined in the constructor and can be accessed throughout the class.
- **Methods**: The `incrementCounter` and `updateUserRole` methods demonstrate how to modify local properties.
- **Logging**: The `this.console` object is used to log property values and track changes.

---

### **Output in Console**

For the second example, the console output will look like this:

```plaintext
Initial Counter: 0
Counter incremented to: 1
User Info: MarceloXP (Developer)
User role updated to: Admin
```

---

### **Why Use Local Properties?**

- **Encapsulation**: Local properties keep your data and logic contained within the class, promoting clean and modular code.
- **Reusability**: Methods that operate on local properties can be reused across different parts of your application.
- **State Management**: Local properties are ideal for managing state within a class instance.

---

Start building smarter and more efficient JavaScript applications with **JsBaseClass**! 🚀