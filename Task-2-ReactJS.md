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
