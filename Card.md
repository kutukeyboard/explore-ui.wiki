Card is a simple rectangular container.

## Basic Usage
```
import { Card } from "explore-ui";
const App=()=>{
  return(
    <Card image="https://yourimage.jpg" rounded={"10px"} theme="danger" />
  )
};
export default App;
```

## Properties
- **theme** : **[default, dark, primary, secondary, success, info, warning, danger]** theme of the component, more about explore ui theme here.
- **shadow** : **[true, false]** to switch between using drop shadow in navbar or not, shadow color will follow theme applied in navbar.
- **border** : **[true, false]** to switch between using border in navbar or not, border color will follow theme applied in navbar.
- **image** : **[url]** showing your company logo in the navbar.