# oddball-code-challenge-repo-1756213273472-bergman-full-stack-engineer

# Coding Challenge

## Problem Description
Hello Josh! As a Full Stack Engineer at Wilcore, you will be responsible for developing and maintaining form-related services on VA.gov. For this coding challenge, you will create a simplified version of a dynamic form builder using React and Ruby on Rails. Your task is to implement a React component that allows users to create and manage forms based on dynamic JSON schema definitions. 

The form should support the following features:
- Render input fields based on schema definitions (e.g., text, number, date, etc.)
- Validate user input according to the schema
- Submit the form data to a backend Rails API
- Display error messages for invalid inputs
- Ensure compliance with accessibility standards

## Requirements
- Create a React component that can generate a form based on a given JSON schema.
- Implement validation logic that checks user input against the schema.
- Develop a Rails API that accepts form submissions and returns appropriate responses.
- Add error handling to the form to display validation errors to the user.
- Ensure that the application meets basic accessibility standards.
- Use Git for version control, and follow best practices for commits and branch management.

## Technical Specifications
### Frontend (React)
- Use React functional components and hooks.
- Manage form state using the `useState` hook.
- Use `fetch` or `axios` to send form data to the Rails API.
- Use a JSON schema for form generation and validation.
- Ensure the form is responsive and accessible.

### Backend (Ruby on Rails)
- Create a Rails application with a single API endpoint to accept form submissions.
- Validate incoming JSON data against a predefined structure.
- Return JSON responses indicating success or failure of the submission.
- Use RSpec for testing the API.

### Sample JSON Schema
Here’s a sample JSON schema to get you started:
```json
{
  "title": "Sample Form",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "minLength": 1
    },
    "age": {
      "type": "integer",
      "minimum": 0
    },
    "email": {
      "type": "string",
      "format": "email"
    }
  },
  "required": ["name", "email"]
}
```

## Evaluation Criteria
- **Functionality:** Does the form render correctly based on the schema? Does it validate inputs and handle submissions appropriately?
- **Code Quality:** Is the code well-organized, readable, and follows best practices?
- **Accessibility:** Does the form meet basic accessibility standards (e.g., labels for inputs, keyboard navigation)?
- **Testing:** Are there tests for the API and the React components?
- **Version Control:** Is the Git history clean and descriptive?

## Submission Instructions
1. Fork the provided GitHub repository [Link to Repository].
2. Implement the requirements outlined above.
3. Ensure your code is well-commented and follows best practices.
4. Write tests for your Rails API and React components.
5. Push your changes to your forked repository and submit a pull request.
6. Include a README.md file with instructions on how to run your application and any additional notes about your implementation.

### Starter Code Files
To help you get started, here are the starter files with intentional bugs:

**1. `FormComponent.js`**
```javascript
import React, { useState } from 'react';

const FormComponent = ({ schema }) => {
    const [formData, setFormData] = useState({});

    const handleChange = (event) => {
        const { name, value } = event.target;
        setFormData({
            ...formData,
            [name]: value,
        });
    };

    const handleSubmit = async (event) => {
        event.preventDefault();
        const response = await fetch('/api/submit', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(formData),
        });
        const result = await response.json();
        console.log(result);
    };

    return (
        <form onSubmit={handleSubmit}>
            {schema.properties && Object.keys(schema.properties).map((key) => {
                const { type } = schema.properties[key];
                return (
                    <div key={key}>
                        <label>{key}</label>
                        <input name={key} type={type} onChange={handleChange} required={schema.required.includes(key)} />
                    </div>
                );
            })}
            <button type="submit">Submit</button>
        </form>
    );
};

export default FormComponent;
```

**2. `routes.rb` (Rails API)**
```ruby
Rails.application.routes.draw do
  post '/api/submit', to: 'forms#submit'
end
```

**3. `forms_controller.rb`**
```ruby
class FormsController < ApplicationController
  def submit
    form_data = params[:form_data]
    
    if form_data.present? # Bug: this logic needs to validate against the schema
      render json: { message: 'Form submitted successfully' }, status: :ok
    else
      render json: { errors: 'Invalid data' }, status: :unprocessable_entity
    end
  end
end
```

Good luck with your coding challenge, Josh! We look forward to your submission!