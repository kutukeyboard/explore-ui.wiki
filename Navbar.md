Navbar is a top navigation component, explore ui uses json data to populate navbar items so it will be more flexible to integrate with user access rights.

## Basic Usage
```
import { Navbar } from "explore-ui";

const menuData = [
  {
    title: "Home",
    url: "",
    sub: [],
  },
  {
    title: "Propducts",
    url: "",
    sub: [
      {
        title: "Laptop",
        url: "",
        sub: [],
      },
      {
        title: "tablet",
        url: "",
        sub: [
          {
            title: "iPAD",
            url: "",
            sub: [],
          },
          {
            title: "galaxy Tab",
            url: "",
            sub: [],
          },
        ],
      },
    ],
  },
  {
    title: "Services",
    url: "",
    sub: [],
  },
];

const App=()=>{
  return(
    <Navbar theme="dark" shadow logo="https://yourlogo.png" brand="Your Brand Name" data={menuData} />
  )
};
export default App; 
```

## Properties
- **theme** : **[default, dark, primary, secondary, success, info, warning, danger]** theme of navbar, more about explore ui theme [here](https://github.com/kutukeyboard/explore-ui/wiki/Theme).
- **shadow** : **[true, false]** to switch between using drop shadow in navbar or not, shadow color will follow theme applied in navbar.
- **border**  : **[true, false]** to switch between using border in navbar or not, border color will follow theme applied in navbar.
- **logo** : **[url]** showing your company logo in the navbar.
- **brand** : **[string]** showing your headline or brand name in the navbar.
- **data** : **[json]** data used to poplulate menu and sub menu in navbar.