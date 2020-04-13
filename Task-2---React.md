### Introduction to React

React is a Javascript library that is used to build **user interfaces**. It simplifies the way in which we make our user interface by allowing us to break it into smaller, reusable pieces called **components**. Another useful feature of React is that it allows us to easily write Javascript within traditional HTML markup by using a syntax called **JSX**. Have a look at their [page](https://reactjs.org)

### Setup

We'll be using a tool called create-react-app to setup our React App locally.

```shell
npx create-react-app my-summer-project
cd my-summer-project
npm start
```
* Go through the Quick Start Guide [here](https://create-react-app.dev/docs/getting-started). At this point you should be able to see your app running at http://localhost:3000. 
* Here's a video walkthrough. [Hello World in React](https://www.youtube.com/watch?v=9hb_0TZ_MVI&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3&index=2).
* Have a look at the folder structure of your project with your editor. [Folder Structure](https://create-react-app.dev/docs/folder-structure)

### Useful Resources
* [ReactJS Crash Course](https://www.youtube.com/watch?v=QFaFIcGhPoM&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3). This crash course by Traversy Media covers all the information you'll need to start.
* [Beginner React Playlist](https://www.youtube.com/watch?v=QFaFIcGhPoM&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3). This playlist will come in handy when you need to learn about one of the specific concepts below.

### React Components

Components let us break our app into reusable chunks which makes it easier to keep our code cleaner. They are of two types:

- Function Components

```javascript
function SayHello() {
  return <h1>Hello!</h1>;
}

//Or an equivalent ES6 Arrow Function
const SayHello = () => <h1>Hello!</h1>;
```

- Class components

```javascript
class SayHello extends React.Component {
  render() {
    return <h1>Hello!</h1>;
  }
}
```

In these examples, all three components would give us the same intended result. The different features of using function vs class components will become evident as we progress.

### Props

Props (properties) is the input data that is passed into a component from its parent component. Props are read-only. They allow us to reuse the same component with different input data. 
```javascript
function SayHello(props) {
  return <h1>Hello {props.name}!</h1>;
}

/*
<SayHello name="Tory"/> would display "Hello Tory!" on our page.
*/
```
Read more on [Components and Props](https://reactjs.org/docs/components-and-props.html)

### State

A component can maintain some internal state or data. Whenever this state changes, the markup will be updated by re-invoking the render() method in a **class** component. In the example below, if the value of **name** is changed, our component would update to show the new value. 

```javascript
class SayHello extends React.Component {
  constructor(props) {
    super(props);
    this.state = { name: "Prince" };
  }
  render() {
    return <span>Hello {this.state.name}!</span>;
  }
}
```
* [State](https://www.youtube.com/watch?v=4ORZ1GmjaMc&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3&index=10) in React.
* [setState()](https://www.youtube.com/watch?v=uirRaVjRsf4&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3&index=11) is used to update the state in a class component.

### Event Handling

Your page could have several places where a user interacts with it. For example, submitting a form once a user enters their email and password and presses the Submit button. The components need to be able to handle these particular events.
[Read more](https://reactjs.org/docs/handling-events.html)

### Using the Fetch API

The Fetch API can be used to send network requests to a server and load new information. This data could then be used on our page.
[Read More](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

## Task

For this task, you'll have to create the UI for a playlist/album section of a music streaming application. 
Here's some inspiration from the Spotify and Apple Music desktop apps. Implement just the major features for now.

<p align="center">
<img src="https://github.com/stupendoussuperpowers/summer-web-20/blob/master/task-2/apple_music.png" width="600">
<img src="https://github.com/stupendoussuperpowers/summer-web-20/blob/master/task-2/spotify.png" width="600">
</p>


Identify parts of the page that should be their own components. Reuse these components where required. Identify whether these components should have some data passed as props or not, or whether it requires state. Focus on getting the basic structure done before thinking of styling.

* Add a header that shows the title of the Album/Playlist along with an image.
* A list of all the songs in the Album/Playlist with some information (Name, Length, Artist, etc). Each song could be it's own component.
* Highlight the song that is currently being played by styling it different. If a user clicks on another song, update the song that's currently being played.
* Make your app pretty!

### Additional features
* Get songs from an API using Fetch instead of hard coding data locally. Do this only after finishing the features mentioned above.
