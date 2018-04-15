This document contains research and plan for building UI library with great UX and accessibility.

## Prior Works on UI library in Elm
- [Elm-UI](http://elm-ui.info/): 
  - Pros: really nice website with live examples of all components.
  - Cons: contains native/kernel codes.
- [Elm-MDL](https://debois.github.io/elm-mdl/)
  - Pros: no native/kernel codes.
  - Cons: still have a dependency on Google MDL CSS code. 

## UI Parts 
Namespace: `UI.Parts`

- Label
- Input
  - Input Text
  - Input Number
  - Masked Input 
  - Checkbox
  - International Phone Input
- Dropdown
  - Single Dropdown: local autocomplete
  - Multi-select Dropdown
- Datepicker
  - Date only
  - Time (analog/digital) only
  - Date and Time (analog/digital) 
- Icon
  - Error
  - Info
  - Warning
  - Success
- Tooltip

## UI Elements
Namespace: `UI.Elements`

- Fields
  - Input
  - Checkbox List
  - Radio List
  - Dropdown
  - Datepicker
- Button
  - Primary Button
  - Secondary Button
  - Link Button
  - Button Group
  - Button Dropdown
- Autocomplete: remote autocomplete
- Message
- Dialog
- Accordion
- Tabs
- Grid/Table
- Progress Indicator
- Spinner
- ...

## UI Patterns
Namespace: `UI.Patterns`

- Form
  - Inline/Compact Form
  - Regular Form
 
## UI Parts
### Input
Features:

- Provides great accessibility with great support for screen-readers.
- Support basic validation with an option to create a custom validator, and possibly a remote validator (maybe?)
- Required indicator
- Label text (visible or invisible)
- (Optional) Help Text

### DropDown

Features:

- Autocomplete
- Multi Select Dropdown

### DatePicker

Features:

- Date Range
- Time Range
- TimeZone configuration


#### Example of forms with good UX
https://alistapart.com/article/inline-validation-in-web-forms

### Accordion

## UI System
### Layered UI
A UI system for managing layer such as modal dialog, menu overlay, tooltip, etc.

### Unique ID
A UI system for automatically generate a unique ID for input element.