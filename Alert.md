Alert is a container to show messages.

## Basic Usage

```
import { Alert. Button } from "explore-ui";
const [showAlert, setShowAlert] = useState()
const App=()=>{
  return(
    <div>
      <Button onClick={()=>setShowAlert(true)}>
        Show Alert
      </Button>
      {showAlert && <Alert size="small" theme="primary" onClose={()=> setShowAlert(false}/> }
    </div>
  )
};
export default App;
```

## Properties
- **size** : **["small", "medium", "large"]** the size of alert component.
- **theme** : **[default, dark, primary, secondary, success, info, warning, danger]** theme of the component, more about explore ui theme [here](https://github.com/kutukeyboard/explore-ui/wiki/Theme).

## Methods
- **onClose** : on close button clicked.