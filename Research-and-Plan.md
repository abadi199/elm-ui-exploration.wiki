This document contains research and plan for building UI library with great UX and accessibility.

## Prior Works on UI library in Elm
- [Elm-UI](http://elm-ui.info/): 
  - Pros: really nice website with live examples of all components.
  - Cons: contains native/kernel codes.
- [Elm-MDL](https://debois.github.io/elm-mdl/)
  - Pros: no native/kernel codes.
  - Cons: still have a dependency on Google MDL CSS code. 

## UI Elements
- Forms
  - Input
    - Input Text
    - Input Number
    - Masked Input 
    - Checkbox
    - Checkbox List
    - Radio List
    - International Phone Input
  - Button
    - Primary Button
    - Secondary Button
    - Link Button
    - Button Group
    - Button Dropdown
  - Dropdown
    - Single Dropdown: local autocomplete
    - Multi-select Dropdown
  - Autocomplete: remote autocomplete
  - Datepicker
    - Date only
    - Time (analog/digital) only
    - Date and Time (analog/digital)
- Message
- Dialog
- Accordion
- Tabs
- Grid/Table
- Progress Indicator
- Spinner
- 
- ...

## UI Patterns
- Form
  - Inline/Compact Form
  - Regular Form
 
### Forms
#### Input
Features:
- Provides great accessibility with great support for screen-readers.
- Support basic validation with an option to create a custom validator, and possibly a remote validator (maybe?)
- Required indicator
- Label text (visible or invisible)
- (Optional) Help Text

#### Example of forms with good UX
https://alistapart.com/article/inline-validation-in-web-forms

### Accordion