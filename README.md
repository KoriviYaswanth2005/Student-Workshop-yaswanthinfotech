# DCL Student Workshop Registration Form

A registration form for the **DCL Student Workshop**, built by **Yaswanth Infotech** for the Dizbloom Technologies project. Students fill in their details and upload a resume, then see a confirmation page.

## Files

```
.
├── index.html        # Registration form
├── FormSubitted.html # Thank-you page shown after submitting the form
├── favicon.png       # Browser tab icon
└── README.md
```

## Form fields

- **Personal details:** first name, last name, date of birth, gender (male, female or other)
- **Contact:** email, phone number, address, city, pincode
- **Education:** qualification, branch (for example CSE or ECE)
- **Skills:** checkboxes for HTML, CSS, JavaScript, Python and other skills, plus a colour preference
- **Resume:** file upload
- **Message:** free-text message to the organisers

## Running it locally

No build step or dependencies are needed. Open `index.html` in a browser.

## Notes

- The form's `action` points to `FormSubitted.html`, so the submission currently just redirects to the thank-you page. Nothing is saved or emailed. Connect the form to a backend or a form service (for example Formspree or Google Forms) before using it to collect real registrations.
- Keep `FormSubitted.html` and `index.html` in the same folder, because the form links to the thank-you page by its relative path.
- Student details are personal data. Don't publish real submissions in this repository.

## Licence

For educational use. © Yaswanth Infotech. All rights reserved.
