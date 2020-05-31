Form is a form container component.

## Basic Usage
```
import { Form } from "explore-ui";
const selectOption = [
  {
    value: "0001",
    label: "Pilihan Satu",
    default: true,
  },
  {
    value: "0002",
    label: "Pilihan Dua",
    default: false,
  },
  {
    value: "0003",
    label: "Pilihan Tiga",
    default: false,
  },
];

const App=()=>{
  const handleFormSubmit = (data) => {
    console.log(data);
  };
  return(
    <Form>
          <Form.Input type="number" name="numberInput" label="Number Input" required min={5} max={20} />
          <Form.Input type="text" name="textInput" label="Text Input" required min={3} />
          <Form.Check data={selectOption} name="checkboxInput" label="Checkbox Input" />
          <Form.Input type="date" name="dateInput" label="Date Input" required />
          <Form.Radio data={selectOption} name="radioInput" label="Radio Input" />
          <Form.Select name="jamet" label="anu panjang" option={selectOption} multiple />
          <div style={{ textAlign: "right" }}>
            <Form.ActionButton theme="success" type="submit" onSubmit={handleFormSubmit} >
              Save
            </Form.ActionButton>
            <Form.ActionButton theme="danger" type="reset">
              Cancel
            </Form.ActionButton>
          </div>
        </Form>
  )
};
export default App;
```

## Validation
Form already have built in simple validation [Required, Min, Max] that apply differently in different component, details will be provided in each form component section. 

## Form Components

### Form.Input
Form.Input used for following data type : 
1. number
2. text
3. date
4. datetime-local
5. password
6. time
7. week
8. file (upload)
9. search
10. range (slider)

#### Form.Input Properties
- **type** : **[string]** the data type of input element.
- **name** : **[string]** the name of the input element that will be used as identifier of form data.
- **label** : **[string]** the label caption for input element.
- **required** : **[true, false]** marking the input is required or not.
- **min** : **[number]** when input type is number, **min** serve as minimun value of the number. when input type is text, **min** serve as minimum character user must input.
- **max** : **[number]** when input type is number, **max** serve as maximum value of the number. when input type is text, **max** serve as maximum character user must input.

### Form.Check
Form.Check is a checkbox input element that uses json data to populate its items.
#### Form.Check Properties
- **name** : **[string]** the name of the input element that will be used as identifier of form data.
- **label** : **[string]** the label caption for input element.
- **data** : **[json]** data used to poplulate checkbox items.

### Form.Radio
Form.Radio is a radio button input element that uses json data to populate its items.
#### Form.Radio Properties
- **name** : **[string]** the name of the input element that will be used as identifier of form data.
- **label** : **[string]** the label caption for input element.
- **data** : **[json]** data used to poplulate radio buutons.

### Form.Select
Form.Select is a selectbox input element that uses json data to populate its items.
#### Form.Select Properties
- **name** : **[string]** the name of the input element that will be used as identifier of form data.
- **label** : **[string]** the label caption for input element.
- **option** : **[json]** data used to poplulate menu and sub menu in navbar.
- **multiple** : **[true, false]** option to support multiple item sellection.

### Form.ActionButton
Form.ActionButton is a Button component to handle form action and get retirn data when submiting form.
#### Form.Select Properties
- **theme** : **[default, dark, primary, secondary, success, info, warning, danger]** theme of the component, more about explore ui theme [here](https://github.com/kutukeyboard/explore-ui/wiki/Theme).
- **type** : **["submit", "button", "reset"]** action type of the button.
- **onSubmit** : **[function]** function called on submit form.