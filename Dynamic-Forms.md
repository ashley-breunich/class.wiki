### Using React to Build a Form

* React offers a stateful, reactive approach to building forms.
* The form data is usually handled by the component rather than the DOM and is usually implemented using controlled components.
  * Each input elements gets a component of its own (we call these dumb components)
  * The container component is responsible for maintaining the state.
  * Callback functions are triggered on events, including change of form control values, or on form submission.
  * The function then pushes the form values into the local state of the component and the data is then said to be controlled by the component. 

* Another technique is called Uncontrolled Components: This is more like traditional HTML forms because the input form data is stored inside the DOM and not within the component. 
  * Components maintain their own state, which they update when the input values change.

The _container component_ renders all of the form elements and handles all of the business logic. The _dumb components_ are concerned with how things look and contain the actual DOM markup. These components receive data and callbacks exclusively as props. 

### Example of a Form Container
```
import React, {Component} from 'react';  

/* Import Components */
import CheckBox from '../components/CheckBox';  
import Input from '../components/Input';  
import TextArea from '../components/TextArea';  
import Select from '../components/Select';
import Button from '../components/Button'

class FormContainer extends Component {  
  constructor(props) {
    super(props);

    this.state = {
      newUser: {
        name: '',
        email: '',
        age: '',
        gender: '',
        expertise: '',
        about: ''

      },

      genderOptions: ['Male', 'Female', 'Others'],
      skillOptions: ['Programming', 'Development', 'Design', 'Testing']

    }
    this.handleFormSubmit = this.handleFormSubmit.bind(this);
    this.handleClearForm = this.handleClearForm.bind(this);
  }

  /* This life cycle hook gets executed when the component mounts */

  handleFormSubmit() {
    // Form submission logic
  }
  handleClearForm() {
    // Logic for resetting the form
  }
  render() {
    return (
      <form className="container" onSubmit={this.handleFormSubmit}>

        <Input /> {/* Name of the user */}
        <Input /> {/* Input for Age */} 
        <Select /> {/* Gender Selection */}
        <CheckBox /> {/* List of Skills (eg. Programmer, developer) */}
        <TextArea /> {/* About you */}
        <Button /> { /*Submit */ }
        <Button /> {/* Clear the form */}
      </form>
    );
  }
}

export default FormContainer;
}
```

I thought this was an interesting way to check and see if a checkbox value exists:
  * The line checked={ props.selectedOptions.indexOf(option) > -1 } might be confusing if you've never used JavaScript's indexOf method before. indexOf checks whether a particular item exists within an array and returns its index. Assuming that option holds a string, it checks whether the string exists within the selectedOptions and if the item doesn't exist in the array, it will return -1. This is the easiest way to populate values to a checkbox group in a form.
```
const CheckBox = (props) => {

    return( <div>
    <label for={props.name} className="form-label">{props.title}</label>
    <div className="checkbox-group">
      {props.options.map(option => {
        return (
          <label key={option}>
            <input
              className="form-checkbox"
              id = {props.name}
              name={props.name}
              onChange={props.handleChange}
              value={option}
              checked={ props.selectedOptions.indexOf(option) > -1 }
              type="checkbox" /> {option}
          </label>
        );
      })}
    </div>
  </div>
);

}
```

This is a great way to CLEAR state:
```
handleClearForm(e) {

      e.preventDefault();
      this.setState({ 
        newUser: {
          name: '',
          age: '',
          gender: '',
          skills: [],
          about: ''
        },
      })
  }
```