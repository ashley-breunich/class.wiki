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