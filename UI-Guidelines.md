This page attempts to establish the rules of thumb, that can be used for any UI design in Recruiterbox or in general.

## Checklist for a good UI

*Note:* Items marked with :construction: are currently not followed in Recruiterbox. We should incorporate them ASAP.

### Responsive design
The UI should work smoothly in all screen sizes

### Always have a loading state for user actions
Any element that triggers any kind of update (submitting a form, deleting an object, etc) should have a loading state, unless it's a pure UI change that is really instantaneous.

#### Loading state for submit buttons
Disable the button and change text to present continuous form of the original text, followed by an ellipsis (`Save Changes` -> `Saving Changes...`)

#### Loading state for deleting an item in a list
The item should be faded with all interactions disabled and an overlaid loading indicator (typically a gif and a message saying "Deleting...")

### Retain focus on user actions
- When an element is clicked, once the corresponding action is completed/canceled, the focus should be retained on the original element

  Ex: `Attach files` link - once you click on the link, and choose some files, the focus should remain on the link

  This can be extended for more complex actions too, like writing a candidate message. This would go a long way for accessibility (for people who prefer navigation using keyboard)

- Whenever a form is shown, the first (or the most appropriate) field in the form should be auto-focused

- :construction: Whenever a confirmation modal is shown, the focus should be on the safer option (the primary button in most cases, except when the action is very serious/irreversible)

- Whenever a new UI element is shown, the first (or the most appropriate) focusable element (if any) in the UI should be auto-focused
  Ex: dropdowns which have input elements, like the "Filter by Openings" dropdown in reports page.

### Textarea
- Pressing `Ctrl+Enter` from any `textarea` should submit the corresponding form
- :construction: Textareas can auto-grow when the content exceeds, in appropriate places.
  
  Could use this [standalone lib](http://www.jacklmoore.com/autosize/) or these react components - [react-growable-textarea](https://github.com/mschipperheyn/react-growable-textarea), [react-textarea-autosize](https://github.com/andreypopp/react-textarea-autosize)

### Formatting date/time values
- A date/time value representing a point-in-time action in the past should be of the format `x <unit>s ago`.

  Ex: `a few seconds ago`, `20 minutes ago`, `17 hours ago`, `2 days ago`, `6 months ago`, `a year ago`

  :bulb: Use [*moment*'s `fromNow`](http://momentjs.com/docs/#/displaying/fromnow/).

- :construction: When a formatted date/time value is hovered on, the complete date-time value must be shown as a tooltip, in the format of `Sat, May 2, 2015 at 5.15 PM`.

- Once a relative date value (like `5 minutes ago`) is rendered, the value should update itself as time passes, if the page is kept open.
  React component to do the same: [react-log-time](https://github.com/vikynandha/react-log-time)

## Disabling vs hiding elements
When a particular action is not available or is irrelevant in a given scenario,
- disable the element
- show a tooltip on hover, explaining why it's disabled

Don't hide it completely. If an element is present in some scenarios and not in others, it would confuse the users. [More detailed explanation here](http://ux.stackexchange.com/a/12761)

## Alignment of buttons
- In a modal or in any UI which is clearly demarcated from the rest of the page (ex: popovers, Bootstrap-style dropdowns), keep the buttons right aligned, with the primary action at the right edge and the cancel or secondary action to the left of it.
- In other in-page forms, keep them left-aligned.

[Related discussion with Girish, viky and Anenth](https://github.com/Aplopio/recruiterbox/issues/10133)

[Same conclusion reached independently by ux.stackexchange.com](http://ux.stackexchange.com/a/13539/21740)

## Formatting text

- Don't leave spaces before punctuations, except for some separators like hyphens. (Often repeated mistake).