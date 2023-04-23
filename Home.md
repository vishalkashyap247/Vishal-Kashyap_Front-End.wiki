Welcome to the Vishal-Kashyap_Front-End wiki!

### Q1. Explain what the simple `List` component does.

Answer: The `List` component is a simple React component that takes an array of `items` as a prop and renders them as an unordered list. Each `item` in the `List` is rendered as a `SingleListItem` component, which is also defined in the code.

The `SingleListItem` component takes four props: `index`, `isSelected`, `onClickHandler`, and `text`. It renders an `<li>` element with a background color that depends on the value of the `isSelected` prop. It also registers a click event handler that calls the `onClickHandler` function with the current index as an argument when the element is clicked.

The `List` component uses the `useState` and `useEffect` hooks to maintain state and manage the selected index. The `selectedIndex` state variable is initially set to `undefined`, but it is reset to `null` whenever the `items` prop changes. When an `item` is clicked, the `handleClick` function is called with the item's index, which updates the `selectedIndex` state variable to that index. The `isSelected` prop of each `SingleListItem` component is then set to `true` if its index matches the `selectedIndex`, or `false` otherwise.

Overall, the `List` component provides a simple way to render a list of items and keep track of which item is currently selected. component provides a simple way to render a list of items and keep track of which item is currently selected.

### Q2. What problems / warnings are there with code?

Answer:
1. The `setSelectedIndex` variable in the `WrappedListComponent` should be a function that updates the `selectedIndex` state variable, not the setter function returned by `useState()`. It should be declared as follows:
`const [selectedIndex, setSelectedIndex] = useState(null);`

2. The `items` prop in the `WrappedListComponent` should be required, not optional. The `defaultProps` for `items` should also be removed.

3. The `propTypes` for the `items` prop in the `WrappedListComponent` are incorrect. The correct shape should be `PropTypes.arrayOf(PropTypes.shape({ text: PropTypes.string.isRequired }))`.

4. The `onClickHandler` prop in the `SingleListItem` component should be called with a function that returns the `onClickHandler` function with the index as an argument. This can be done using an arrow function, like this:
`onClick={() => onClickHandler(index)}`

5. The `isSelected` prop in the `SingleListItem` component should be a boolean that determines whether the item is selected or not. It should not be the `selectedIndex` state variable itself.

### Q3. Fixed and Optimized code here or [click here](https://github.com/vishalkashyap247/Vishal-Kashyap_Front-End/blob/main/List.jsx) or just check code section and List.jsx file
```javascript
import React, { useState, useEffect, memo } from "react";
import PropTypes from "prop-types";


// Single List Item
const SingleListItem = memo(({ index, isSelected, onClick, text }) => {
  return (
    <li
      style={{ backgroundColor: isSelected ? "green" : "red" }}
      onClick={onClick}
    >
      {text}
    </li>
  );
});


SingleListItem.propTypes = {
  index: PropTypes.number,
  isSelected: PropTypes.bool,
  onClick: PropTypes.func.isRequired,
  text: PropTypes.string.isRequired,
};


// List Component
const List = memo(({ items = [] }) => {
  const [selectedIndex, setSelectedIndex] = useState(null);

  useEffect(() => {
    setSelectedIndex(null);
  }, [items]);

  const handleClick = (index) => () => {
    setSelectedIndex(index === selectedIndex ? null : index);
  };

  return (
    <ul style={{ textAlign: "left" }}>
      {items.map((item, index) => (
        <SingleListItem
          key={index}
          onClick={handleClick(index)}
          text={item.text}
          index={index}
          isSelected={index === selectedIndex}
        />
      ))}
    </ul>
  );
});


List.propTypes = {
  items: PropTypes.arrayOf(
    PropTypes.shape({
      text: PropTypes.string.isRequired,
    })
  ),
};


export default List;
```

### Hope this works, Thankyou