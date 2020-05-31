Gris is a container component that uses css grid, it will automatically set its children in a css grid layout form.

## Basic Usage

```
import { Grid } from "explore-ui";

const App=()=>{
  return(
    <Grid type="column" gap={10}>
      <div>First Column</div>
      <div>Second Column</div>
      <div>Third Column</div>
    </Grid>
  )
};
export default App; 
```

## Properties
- **type** : **[column, row]** orientation of grid child elements, the default type is column.
- **gap** : **[numeric]** gap value for the grid using pixel(px) unit.
- **minWidth** : **[string]** minimum width of a child elements on column type grid using string pixel ("200px").