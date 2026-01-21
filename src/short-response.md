# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

**Accessibility** is the practice of designing websites so that **all users** can effectively interact with the website. This matters because those who need to use screen readers to interact with websites should have **equal access to website content and functionality**. One way that labels make form inputs more accessible is that they **allow screen readers to announce the `label`** when it is focused. Another way is that labels provide a **larger clickable area** when the `label` is clicked because it focuses the associated `input`.

## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

The `for` attribute is used on the `label` element to **connect the `label` to an `input`**. The `name` attribute is used to **identify the form data** when it is submitted. The `id` attribute is used on the `input` element and **must match** the value of the `for` attribute, which allows the **`label` and `input` to be properly connected**.

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

We use specific `input` types because they help **define the expected type of data** that should be entered. For example, an `email` input provides built-in validation and prompts users to enter a **properly formatted email address**, rather than just any text. These advantages help users enter and submit the **correct type of data more easily**.

## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

An example of a real web application that uses a form is a _newsletter subscription form_. The application takes in the form data and **stores the user’s email address on a server**, then usually sends a welcome or confirmation email to verify that the submission was successful and that the user will now receive future newsletter emails.
