# oddball-code-challenge-repo-1754946363386

# Coding Challenge

## Problem Description
You are tasked with building a simple full-stack application for managing dynamic forms for a fictional company called Wilcore. The application should allow users to create, validate, and submit forms. It will consist of a front-end built with React and a back-end built with Ruby on Rails. You will also implement a basic API to handle form submissions and validation.

## Requirements
1. **Frontend (React)**
   - Build reusable React components for form fields (text input, select dropdown, checkbox).
   - Implement dynamic schema-based forms using JSON schema.
   - Validate user inputs on the client side and display appropriate error messages.
   - Ensure that the app is compliant with WCAG accessibility standards.

2. **Backend (Ruby on Rails)**
   - Set up a Rails API that supports form submissions.
   - Create a simple endpoint to receive form data and validate it on the server side.
   - Implement error handling for invalid submissions.

3. **Data Management**
   - Use a JSON file to store form schemas and submitted form data.
   - Each form submission should be recorded in the JSON file, with a timestamp for each submission.

4. **Deployment**
   - Use Docker to containerize your application for deployment.
   - Write a simple README file that includes instructions for running the application locally.

## Technical Specifications
- **Frontend**: React, React Router, Axios for API calls.
- **Backend**: Ruby on Rails with JSON API.
- **Data Storage**: JSON file for storing form schemas and submissions.
- **Styling**: Use a CSS framework of your choice (Bootstrap, Tailwind, etc.).
- **Testing**: Basic unit tests for both front-end and back-end components.

## Evaluation Criteria
1. **Functionality**: Does the application meet the specified requirements? Are the forms dynamic and do they validate correctly?
2. **Code Quality**: Is the code well-structured, readable, and maintainable? Are proper coding conventions followed?
3. **Accessibility**: Does the application adhere to accessibility standards? Are there ARIA attributes where necessary?
4. **Testing**: Are there sufficient tests for both the front-end and back-end?
5. **Documentation**: Is the README file comprehensive and clear?

## Submission Instructions
1. Create a GitHub repository for your project.
2. Implement the application according to the specifications above.
3. Push your code to the repository and ensure it is publicly accessible.
4. Submit the link to your GitHub repository along with a brief description of your approach and any challenges faced during development.

---

### Starter Code Files

**`frontend/src/App.js`**
```javascript
import React from 'react';
import Form from './components/Form';

function App() {
  return (
    <div className="App">
      <h1>Wilcore Dynamic Form</h1>
      <Form />
    </div>
  );
}

export default App;
```

**`frontend/src/components/Form.js`**
```javascript
import React, { useState } from 'react';
import axios from 'axios';

const Form = () => {
  const [formData, setFormData] = useState({});
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({ ...formData, [name]: value });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    // Validate form data here (this is where the bug is)
    if (validateForm()) {
      try {
        await axios.post('/api/submit', formData);
        alert('Form submitted successfully!');
      } catch (error) {
        console.error("Error submitting form:", error);
      }
    }
  };

  const validateForm = () => {
    // Add validation logic
    return true;
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" name="name" onChange={handleChange} required />
      <input type="email" name="email" onChange={handleChange} required />
      <button type="submit">Submit</button>
      {errors.name && <span>{errors.name}</span>}
      {errors.email && <span>{errors.email}</span>}
    </form>
  );
};

export default Form;
```

**`backend/app/controllers/forms_controller.rb`**
```ruby
class FormsController < ApplicationController
  def submit
    # Simulating form submission handling (this is where the bug is)
    form_data = params[:form_data]
    
    # Save to JSON file logic here
    render json: { message: 'Form submitted successfully' }, status: :created
  end
end
```

**`backend/config/routes.rb`**
```ruby
Rails.application.routes.draw do
  post '/api/submit', to: 'forms#submit'
end
```

### Notes
- **Bugs**: There are intentional bugs in the form validation logic on the frontend and in the backend form submission handling. Identify and fix them as part of your challenge.
- Make sure to follow the best practices for React and Ruby on Rails development.

Good luck!