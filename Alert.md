Alert is a container to show messages.

## Basic Usage

```
import { Alert } from "explore-ui";

const App=()=>{
  return(
    <Alert size="small" theme="primary" />
  )
};
export default App;
```

## Properties
- **size** : **["small", "medium", "large"]** the size of alert component.
- **theme** : **[default, dark, primary, secondary, success, info, warning, danger]** theme of the component, more about explore ui theme [here](https://github.com/kutukeyboard/explore-ui/wiki/Theme).