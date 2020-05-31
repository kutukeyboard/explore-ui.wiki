Tab is a simple tabbed view container.

## Basic Usage
```
import { Tab } from "explore-ui";

const App=()=>{
  return(
    <Tab activeTab="1">
      <Tab.Item tab="Tab 1" id="1">
        <p>Tab 1</p>
      </Tab.Item>
      <Tab.Item tab="Tab 2" id="2">
        <p>Tab 2</p>
      </Tab.Item>
    </Tab>
  )
};
export default App;
```

## Properties
### Tab Properties
- **activeTab** : **[string]** to identify which Tab.Item will be visible by default.
### Tab.Item Properties
- **tab** : **[string]** tab item name used as a tab name.
- **id** : **[string]** tab identifier.