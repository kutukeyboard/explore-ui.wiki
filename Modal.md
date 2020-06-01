Modal is a Simple pop-up view container.

## Basic Usage
```
import { Modal, Button } from "explore-ui";
const [showModal, setShowModal] = useState()
const App=()=>{
  return(
    <div>
      <Button onClick={()=>setShowModal(true)}>
        Show Modal
      </Button>
      {showModal && <Modal title="Modal Title" theme="primary" onClose={()=> setShowModal(false}/> }
    </div>
  )
};
export default App;
```

## Properties
- **title** : **[string]** the title of the modal.
- **theme** : **[default, dark, primary, secondary, success, info, warning, danger]** theme of the component, more about explore ui theme here.

## Methods
- **onClose** : on close button clicked.