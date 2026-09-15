# Tanaka Dengende - Profile

A semantic HTML5 profile and mini-portfolio created for the CIS2103
Web Technologies Practical Assignment 1 at Africa University.

## Project Description

This project is a one-page personal profile and mini-portfolio built
using semantic HTML5. It contains an About Me section, skills,
projects and a Contact Me form with native HTML5 validation.

## Technologies Used

- HTML5
- Git
- GitHub

## Website Sections

The website contains the following sections:

- About Me
- Skills
- Projects
- Contact Me

## Contact Form

The Contact Me form contains:

- Full Name
- Email Address
- Phone Number
- Subject
- Message

Each form field has a properly associated label. Native HTML5
validation is used through attributes such as `required`,
`type="email"`, `minlength`, and `pattern`.

## AI-Assisted Content

AI was used to help draft the About Me section as required by the
assignment.

The exact prompt, raw AI output, edited version and reflection are
included in `PROMPT_LOG.md`.

## Accessibility

The Contact Me form was designed with accessibility in mind. Each
form field has a properly associated label using the `for` and `id`
attributes.

### Peer Review Issue

During the Thursday peer review, the accessibility of the Contact Me
form was identified as an area that needed improvement because the
form fields needed clear labels.

### Fix Applied

I added a `<label>` element for every form field and connected each
label to its corresponding input using matching `for` and `id`
attributes. I also added native HTML5 validation such as `required`,
`type="email"`, `minlength`, and `pattern` to help users identify
incorrect or missing information when completing the form.

These changes make the form clearer and easier to use while also
improving accessibility for users who rely on assistive technologies.

## Version Control

Git was used to track the development of the project through
incremental commits.

The project includes meaningful commits for:

- Building the semantic HTML5 structure
- Adding the Contact Me form and validation
- Adding project documentation and AI prompt log

## Author

Tanaka Dengende

Africa University

College of Engineering and Applied Sciences