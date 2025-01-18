# JsBaseClass Documentation

**JsBaseClass** is a lightweight and extensible JavaScript base class designed to simplify common tasks such as logging, event handling, browser detection, and cookie management. This documentation serves as a quick reference guide for integrating and using the library in your projects.

---

## **Table of Contents**

1. [Installation](#installation)
   - [Via Script Tag](#via-script-tag)
   - [Via CDN](#via-cdn)
2. [Core Features](#core-features)
   - [Custom Console Logging](#1-custom-console-logging)
   - [Event Handling](#2-event-handling)
   - [Browser Detection](#3-browser-detection)
   - [Cookie Management](#4-cookie-management)
3. [Extending JsBaseClass](#extending-jsbaseclass)
4. [Axios Integration](#axios-integration)
5. [Basic Usage](#basic-usage)
   - [Minimal Example](#1-minimal-example)
   - [Local Class Properties](#2-local-class-properties)
   - [Example with Instance Variables](#3-example-with-instance-variables)
6. [Boilerplate](#boilerplate)
7. [License](#license)
8. [Contributing](#contributing)

---

## **Installation**

### **Via Script Tag**
Include the library in your project using a script tag:

```html
<!-- Development (with logging enabled) -->
<script src="path/to/jsBaseClass.min.js" data-silent="false"></script>

<!-- Production (with logging disabled) -->
<script src="path/to/jsBaseClass.min.js" data-silent="true"></script>
```

### **Via CDN**
Use the latest version via jsDelivr:

```html
<script src="https://cdn.jsdelivr.net/gh/marceloxp/jsBaseClass@main/dist/jsBaseClass.min.js"></script>
```

---

## **Core Features**

### **1. Custom Console Logging**
- **Methods**:
  - `this.console.log(message)`: Standard log.
  - `this.console.info(message)`: Informational log.
  - `this.console.warn(message)`: Warning log.
  - `this.console.error(message)`: Error log.
  - `this.console.trace(message)`: Trace log.
- **Customization**:
  - `this.console.setColor(color)`: Set a custom color for logs.
  - `this.console.setRandomColor()`: Use a random color for logs.

#### Example:
```javascript
this.console.setColor('#3498db'); // Blue
this.console.log('This is a log message.');
this.console.error('This is an error!');
```

---

### **2. Event Handling**
- **Methods**:
  - `this.on(eventName, callback)`: Listen to a custom event.
  - `this.trigger(eventName, detail)`: Trigger a custom event.

#### Example:
```javascript
this.on('my-event', (event) => {
    this.console.log('Event received:', event.detail);
});

this.trigger('my-event', { message: 'Hello, World!' });
```

---

### **3. Browser Detection**
- **Properties**:
  - `this.browser.name`: Browser name (e.g., Chrome, Firefox).
  - `this.browser.version`: Browser version.
- **Helpers**:
  - `this.is.chrome`: Check if the browser is Chrome.
  - `this.is.firefox`: Check if the browser is Firefox.
  - `this.is.safari`: Check if the browser is Safari.
  - `this.is.ie`: Check if the browser is Internet Explorer.
  - `this.is.edge`: Check if the browser is Edge.

#### Example:
```javascript
this.console.log('Browser:', this.browser.name);
this.console.log('Is Chrome?', this.is.chrome);
```

---

### **4. Cookie Management**
- **Methods**:
  - `this.setCookie(name, value, options)`: Set a cookie.
  - `this.getCookie(name)`: Get a cookie.
  - `this.removeCookie(name, options)`: Remove a cookie.
  - `this.setJsonCookie(name, value, options)`: Set a JSON cookie.
  - `this.getJsonCookie(name, defaultValue)`: Get a JSON cookie.

#### Example:
```javascript
this.setCookie('username', 'MarceloXP', { expires: 7 });
const username = this.getCookie('username');
this.removeCookie('username');

const userSettings = { theme: 'dark', notifications: true };
this.setJsonCookie('user_settings', userSettings, { expires: 7 });
const settings = this.getJsonCookie('user_settings');
```

---

## **Extending JsBaseClass**

To use `JsBaseClass`, extend it in your own class and implement the `handle` method:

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

---

## **Axios Integration**

Use Axios for HTTP requests within a class that extends `JsBaseClass`:

```javascript
class ClassAxios extends JsBaseClass {
    async handle() {
        await this.getData();
    }

    async getData() {
        try {
            const response = await axios.get('https://jsonplaceholder.typicode.com/todos/1');
            this.console.log('Data:', response.data);
        } catch (error) {
            this.console.error('Error:', error.message);
        }
    }
}

window.objAxios = new ClassAxios();
objAxios.init();
```

---

## **Basic Usage**

### **1. Minimal Example**

Here’s the most basic example of using **JsBaseClass**. This example initializes the class and logs a message to the console.

### **JavaScript**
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

### **Explanation**
- **`handle` Method**: This is the main entry point for your class. It runs as soon as the class is instantiated and `init` is called. Use this method for initialization code that doesn’t depend on the DOM being fully loaded.
  
- **`onDomContentLoaded` Method**: This method is automatically triggered when the `DOMContentLoaded` event fires, meaning the DOM is fully loaded and ready for manipulation. Use this method for code that depends on the DOM, such as selecting elements or binding events.

- **`this.console`**: The built-in logging system provides color-coded logs for better readability, making it easier to debug and track the flow of your application.

- **Initialization**: The class is instantiated and initialized using `window.myApp = new MyApp(); myApp.init();`. This ensures that both the `handle` and `onDomContentLoaded` methods are properly set up and executed at the right time.

---

### **2. Local Class Properties**

In this example, we expand the basic usage to include local class properties. These properties can be used to store data or state specific to the class instance.

### **JavaScript**
```javascript
class MyApp extends JsBaseClass {
    constructor() {
        super();
        // Define local properties
        this.counter = 0;
    }

    async handle() {
        // Access and modify local properties
        this.console.log(`Initial Counter: ${this.counter}`);
        this.incrementCounter();
    }

    incrementCounter() {
        this.counter += 1;
        this.console.log(`Counter incremented to: ${this.counter}`);
    }
}

// Initialize the app
window.myApp = new MyApp();
myApp.init();
```

### **Explanation**
- **Local Properties**: The `counter` property are defined in the constructor and can be accessed throughout the class.
- **Methods**: The `incrementCounter` method demonstrate how to modify local properties.
- **Logging**: The `this.console` object is used to log property values and track changes.

---

### **Output in Console**

For the second example, the console output will look like this:

```plaintext
Initial Counter: 0
Counter incremented to: 1
```

---

### **Why Use Local Properties?**

- **Encapsulation**: Local properties keep your data and logic contained within the class, promoting clean and modular code.
- **Reusability**: Methods that operate on local properties can be reused across different parts of your application.
- **State Management**: Local properties are ideal for managing state within a class instance.

---

### **3. Example with Instance Variables**

In this example, we demonstrate how to pass an instance variable (e.g., an API key) when creating a new instance of the class. This allows you to initialize the class with specific data or configurations.

### **JavaScript**
```javascript
class MyApp extends JsBaseClass {
    constructor(apiKey) {
        super();
        // Store the API key as a local property
        this.apiKey = apiKey;
    }

    async handle() {
        // Use the API key in your initialization logic
        this.console.log(`API Key: ${this.apiKey}`);

        // Example: Make an API request using the key
        await this.fetchData();
    }

    async fetchData() {
        try {
            this.console.info('Fetching data...');
            const response = await axios.get('https://api.example.com/data', {
                headers: {
                    Authorization: `Bearer ${this.apiKey}`, // Use the API key in the request
                },
            });
            this.console.log('Data fetched:', response.data);
        } catch (error) {
            this.console.error('Error fetching data:', error);
        }
    }
}

// Initialize the app with an API key
window.myApp = new MyApp('your_api_key_here');
myApp.init();
```

### **Explanation**
- **Instance Variable (`apiKey`)**: The `apiKey` is passed to the constructor when the class is instantiated. This allows you to configure the class with specific data (e.g., an API key) at runtime.
- **Usage in Methods**: The `apiKey` is stored as a local property (`this.apiKey`) and can be used throughout the class, such as in the `fetchData` method to authenticate API requests.
- **Initialization**: The class is instantiated with `window.myApp = new MyApp('your_api_key_here');`, passing the API key as an argument.

---

### **Output in Console**

For this example, the console output will look like this:

```plaintext
API Key: your_api_key_here
Fetching data...
Data fetched: { ... }
```

---

### **Why Use Instance Variables?**

- **Flexibility**: Instance variables allow you to configure the class with specific data or settings when it’s created.
- **Encapsulation**: By passing data through the constructor, you keep the class self-contained and avoid relying on global variables.
- **Reusability**: The same class can be reused with different configurations by passing different values to the constructor.

---

## **Boilerplate**

Here’s a basic boilerplate to get started:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JsBaseClass Example</title>
    <script src="https://cdn.jsdelivr.net/gh/marceloxp/jsBaseClass@main/dist/jsBaseClass.min.js"></script>
</head>
<body>
    <h1>JsBaseClass Example</h1>
    <script>
        class MyApp extends JsBaseClass {
            async handle() {
                this.console.log('JsBaseClass is working!');
            }
        }

        const app = new MyApp();
        app.init();
    </script>
</body>
</html>
```

---

## **License**
**JsBaseClass** is licensed under the MIT License.

---

## **Contributing**
Contributions are welcome! Open an issue or submit a pull request on the [GitHub repository](https://github.com/marceloxp/jsBaseClass).

---

This documentation provides a quick reference to the core features and usage of **JsBaseClass**. For more detailed examples and advanced use cases, refer to the [JsBaseClass Wiki](https://github.com/marceloxp/jsBaseClass/wiki/). 🚀
