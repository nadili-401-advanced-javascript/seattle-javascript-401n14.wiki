## Read
[building forms in react](https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y)

#  Controlled Component

React offers a stateful, reactive approach to building forms. Unlike other DOM elements, HTML form elements work differently in React. The form data, for instance, is usually handled by the component rather than the DOM, and is usually implemented using controlled components. 

The form’s structure is similar to those of the usual HTML forms. However, each input element gets a component of its own, which we call dumb components. The container component is responsible for maintaining the state. The difference is, we're using a callback function to handle form events and then using the container’s state to store the form data. This gives your component better control over the form control elements and the form data.

React's composition model lets you organize your React components into smaller reusable code. Each component exists as an independent functional unit and an hierarchy of components can be used to represent a specific feature. This structure works particularly well with forms. You can create custom components for <input>, <textarea>, <select>, etc. and reuse them to compose a FormContainer component.

FormContainer is a container component that renders all of the form elements and handles all of the business logic. We call it a container component because it takes care of updating the state of the form, handling form submission, and making API calls/dispatching Redux actions. The dumb components or presentational components are concerned with how things look and contain the actual DOM markup. These components receive data and callbacks exclusively as props.




## Watch
* [Luke W modern form design](https://channel9.msdn.com/Events/MIX/MIX10/EX03)
* [form design](https://www.youtube.com/watch?v=hPS7LUW7SlA)

## Skim
* [redux-form](https://redux-form.com/)
* [json-schema-form](https://github.com/mozilla-services/react-jsonschema-form)

## Bookmark
* [json-schema-form playground](https://mozilla-services.github.io/react-jsonschema-form/)
