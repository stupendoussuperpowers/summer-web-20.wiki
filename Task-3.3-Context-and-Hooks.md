# Context API

#### Problems faced without context API

Let's say we have a component called NavItem which is needs a prop for the color
of it's text. This component is rendered by a Navigation component which in turn
is rendered by the App component. The App component has the state of the
selected NavItem and thus we pass down the color for the NavItem from here to
the Navigation component, which again passes it down to the NavItem component.

```
App -> Navigation -> NavItem
```

Notice how we needed to send down the prop to Navigation even though we didn't
use it there for anything but passing it down as a prop to it's child component.
This may not be a problem for a small project but when the project has a large
number of components it becomes a cumbersome task and adds a lot of unnecessary
code.

> "Context provides a way to pass data through the component tree without having
> to pass props down manually at every level." - React docs

### Using context

`const MyContext = React.createContext(defaultValue);`

This just gives you a context object which you can use in components by
subscribing to MyContext. The component will use the context value from the
closest Provider above it in the tree.

`<MyContext.Provider value={}>`

All Context objects have a default Provider component which allows the
components which use the Context to subscribe to it.

Read more about Context on the official
[docs](https://reactjs.org/docs/context.html).

## Hooks

Hooks let us use state and other features in functional components. They were
introduced in React 16.8 and any version before that does not support hooks.

Hooks do not work in classes. Some of the common hooks are:

- [useEffect](https://reactjs.org/docs/hooks-effect.html)
- [useState](https://reactjs.org/docs/hooks-state.html)
- [useContext](https://reactjs.org/docs/hooks-reference.html#usecontext)
- The other built-in hooks available to us can be found
  [here](https://reactjs.org/docs/hooks-reference.html)

# Task

Your task for this elective will be to improve the previously made music app
which will now have various features listed below:

- Add a page that shows a list of all songs available
- Add another page to show a list of playlists available.
- Allow adding, removing songs from a playlist
- Allow creation and deletion of playlists.
- Navbar ofcourse to switch between pages.
- Make it look pretty!!!

Here's a useful [video](https://www.youtube.com/watch?v=XuFDcZABiDQ) that might
help you out in order to uunderstand how to go aout with the initial setup for
your application