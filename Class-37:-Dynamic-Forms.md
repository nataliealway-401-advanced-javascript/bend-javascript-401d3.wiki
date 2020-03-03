# Dynamic  Forms
Forms are the most common way for a user to ask for information over the internet.

## Controlled Components
The forms structure isn't unlike that of the usual HTML forms. The difference is that each input has its own component. The input components are called dumb components. And they are inside of a container component that handles the state of the input. Call back functions are triggered on events. ie submit and changing form values.

## Uncontrolled Components
Components are responsible for storing and updating their state. They are more straight forward.

### Tag Types:
* `<Input />` : The <Input /> component displays a one-line input field. The input type could be either text or number. Let's have a look at the props that we need to create an <Input /> component.
* `<Select />` : The <Select /> component displays a list of drop-down items. Usually, there will be a placeholder text or a default value for the drop-down
* `<CheckBox/>` : Checkboxes might appear a bit more complicated because arrays are involved. But both <CheckBox> and <Select> are similar in terms of props
* `<Button />` : Buttons are easiest of the lot. You can keep the <Button /> component fairly simple and easy
* `<TextArea />` : larger text box