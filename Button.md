Button is a button component.

## Basic Usage
```
import { Button } from "explore-ui";
const App=()=>{
  return(
    <Button theme="dark" />
  )
};
export default App; 
```

## Properties
- **theme** : **[default, dark, primary, secondary, success, info, warning, danger]** theme of the component, more about explore ui theme [here](https://github.com/kutukeyboard/explore-ui/wiki/Theme).
- **size** : ["small", "medium", "large"] the size of button component.

## Methods
- **onClick** : on button clicked.