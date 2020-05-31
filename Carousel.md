Carausel is a  slideshow component for cycling through images.

## Basic Usage 
```
import { Carousel } from "explore-ui";
const carouselData = [
  {
    id: 1,
    image: "https://image1.jpg",
    description: "Tempor duis aliqua reprehenderit excepteur ad nostrud non sint nostrud anim amet.",
  },
  {
    id: 2,
    image: "https://image2.jpg",
    description: "Elit deserunt voluptate eu nisi adipisicing qui.",
  },
]

const App=()=>{
  return(
    <Carousel data={carouselData} theme="dark" />
  )
};
export default App;
```

## Properties
- **theme** : **[default, dark, primary, secondary, success, info, warning, danger]** theme of navbar, more about explore ui theme [here](https://github.com/kutukeyboard/explore-ui/wiki/Theme).
- **data** : **[json]** data used to poplulate menu and sub menu in navbar.