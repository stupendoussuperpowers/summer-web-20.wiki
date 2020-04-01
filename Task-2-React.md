### Introduction to React 
React is a Javascript library that is used to build **user interfaces**. It simplifies the way in which we make our user interface by allowing us to break it into smaller, reusable pieces called **components**. Another useful feature of React is that it allows us to easily write Javascript within traditional HTML markup by using a syntax called **JSX**.

### Setup
We'll be using a tool called create-react-app to setup our React App locally.
```shell
npx create-react-app my-summer-project
cd my-summer-project
npm start
```

### React Components

Components are of two types:
* Function Components
```javascript
function SayHello(){
  return <h1>Hello!</h1>
}

//Or an equivalent ES6 Arrow Function
const SayHello = () => <h1>Hello!</h1>
```

* Class components
```javascript
class SayHello extends React.Component {
  render(){
    return <h1>Hello!</h1>
  }
}
```

In these examples, all three components would give us the same intended result. The different features of using function vs class components will become evident as we progress.

### Props
Props (properties) is the input data that is passed into a component from its parent component. Props are read-only. They allow us to reuse the same component with different input data. 
```javascript
function SayHello(props){
  return <h1>Hello {props.name}!</h1>
}

/*
<SayHello name="Tory"/> would display "Hello Tory!" on our page.
*/
```

### State
A component can maintain some internal state or data. Whenever this state changes, the markup will be updated by re-invoking the render() method.

```javascript
class SayHello extends React.Component{ 
  constructor(props){
    super(props);
    this.state = { name: "Prince" };
  }
  render(){ 
      return <span>Hello {this.state.name}!</span> 
   } 
} 
```

### Event Handling
Your page could have several places where a user interacts with it. For example, submitting a form once a user enters their email and password and presses the Submit button. 
[Read more](https://reactjs.org/docs/handling-events.html)


### Using the Fetch API
The Fetch API can be used to send network requests to a server and to load new information. This data could then be used on our page. 
[Read More](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

