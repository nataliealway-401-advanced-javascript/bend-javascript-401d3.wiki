# Dynamic  Forms
Forms are the most common way for a user to ask for information over the internet.

## Controlled Components
The forms structure isn't unlike that of the usual HTML forms. The difference is that each input has its own component. The input components are called dumb components. And they are inside of a container component that handles the state of the input. Call back functions are triggered on events. ie submit and changing form values.

## Uncontrolled Components
Components are responsible for storing and updating their state. They are more straight forward.

### Tag Types:
* `<Input />` : The <Input /> component displays a one-line input field. The input type could be either text or number. Let's have a look at the props that we need to create an <Input /> component.
   * type — The type prop determines whether the input field rendered is of type, text, or number. For instance, if the value of type is equal to number, then <input type="number" /> will be rendered. Otherwise, <input type="text" /> gets rendered.
   * title — The value of the title prop will be displayed as a label of that particular field.
   * name — This is the name attribute for the input.
   * value — The value (either text or number) that should be displayed inside the input field. You can use this prop to give default value.
   * placeholder — An optional string that you can pass so that the input field displays a placeholder text.
   * handleChange — A control function that gets triggered when the input control element's value changes. The function then updates the state of the parent component and passes the new value through the value prop.


* `<Select />` : The <Select /> component displays a list of drop-down items. Usually, there will be a placeholder text or a default value for the drop-down
   * title — The value of the title prop be displayed as label of the <select> element.
   * name — The name attribute for the <select> element.
options — An array of available options. For instance, we are using the <select /> to display a drop-down list of gender options.
   * value — The value prop can be used to set the default value of the field.
   * placeholder — A short string that populates the first <option> tag.
   * handleChange — A control function that gets triggered when the input control element's value changes. The function then updates the state of the parent component and passes the new value through the value prop.


* `<CheckBox/>` : Checkboxes might appear a bit more complicated because arrays are involved. But both <CheckBox> and <Select> are similar in terms of props
   * title — Already covered.
   * name — Already covered.
   * options — An array of available options. The array is usually composed of strings that end up being the label and the value of each checkbox.
   * selectedOptions — An array of selected values. If the user had selected certain choices beforehand, the selectedOptions array would be populated with those values. This is synonymous to the <Select /> component's value prop.
* handleChange — Already covered.

* `<Button />` : You can keep the <Button /> component fairly simple and easy
   * title — Text for the button.
   * action — Callback function
   * style — Style objects can be passed as props.
* `<TextArea />` : larger text box