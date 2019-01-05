### Using React to Build a Form

* React offers a stateful, reactive approach to building forms.
* The form data is usually handled by the component rather than the DOM and is usually implemented using controlled components.
  * Each input elements gets a component of its own (we call these dumb components)
  * The container component is responsible for maintaining the state.
  * Callback functions are triggered on events, including change of form control values, or on form submission.
  * The function then pushes the form values into the local state of the component and the data is then said to be controlled by the component. 
