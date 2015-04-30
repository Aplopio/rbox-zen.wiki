This page attempts to establish the rules of thumb, that can be used for any UI design in Recruiterbox or in general.

## Checklist for a good UI
### Responsive design
The UI should work smoothly in all screen sizes

### Retain focus on user actions
- When an element is clicked, once the corresponding action is completed/canceled, the focus should be retained on the original element

  Ex: `Attach files` link - once you click on the link, and choose some files, the focus should remain on the link

  This can be extended for more complex actions too, like writing a candidate message. This would go a long way for accessibility (for people who prefer navigation using keyboard)

- Whenever a form is shown, the first (or the most appropriate) field in the form should be auto-focused

- Whenever a confirmation modal is shown, the focus should be on the safer option (the primary button in most cases, except when the action is very serious/irreversible)

- Whenever a new UI element is shown, the first (or the most appropriate) focusable element (if any) in the UI should be auto-focused
  Ex: dropdowns which have input elements, like the "Filter by Openings" dropdown in reports page.

### Submitting forms from textatrea
- Pressing Ctrl+Enter from any `textarea` should submit the corresponding form

## Disabling vs hiding elements
When a particular action is not available or is irrelevant in a given scenario,
- disable the element
- show a tooltip on hover, explaining why it's disabled

Hiding the element in this cases would confuse the users. [More detailed explanation here](http://ux.stackexchange.com/a/12761)
