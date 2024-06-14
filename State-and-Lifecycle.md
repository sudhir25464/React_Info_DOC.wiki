### State in React

**State in React is a built-in object used to store data about a component. This data can change over time and controls how the component behaves and renders.**

**State vs Props: Props are passed from parent to child and are immutable. State is managed within the component and can change.**

`class MyComponent extends React.Component {`
  `constructor(props) {`
    `super(props);`
    `this.state = { count: 0 };`
  `}`

  `render() {`
    `return <div>{this.state.count}</div>;`
  `}`
`}`
***

