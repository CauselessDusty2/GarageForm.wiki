# Welcome to the GarageForm wiki!
## # Style Guide

Each Component will have its own css file, page styles are done in the App.css file

### App Styles (/App.css)
* **Body** - The body of the page
* **label** - style for labels
* **#root** - The react section
* **#appContainer** - style for the container of the landing page
* **#backButton** - style for the back button
* **.infoSection** - additional class for the styling the container component
* **.textInput** - class for the text input fields
* **.childSelection** - class for a child selection (a selection showing only when another section has been selected)
* **.childSelection2** - class for a 2nd level child selection  (a selection showing only when another child section has been selected)
* **.childSelection3** - class for a 3rd level child selection (a selection showing only when another 2nd child section has been selected)
* **.childSelection4** - class for a 4th level child selection (a selection showing only when another 3rd child section has been selected)
* **.page** - class for the pages (used for pages with a selection list)

***

### # Additional Info Styles (src/Components/AdditionalInfo.css)
* **.infoSection** - (styled in App.css)
* **.textInput** - class for the text input field

### Button Styles
* **#toggleButton** - id for the toggle button to toggle between advanced and basic
* **a** - element for submit button
* **.submit** - class for submit button

### # Container Styles (src/Components/Contianer.css)
* **.container** - class for the container styles
* Accepts custom id's and styles passed from other pages and components, they will be styled in the components they are sent from.

### # Card Container Styles (src/Components/CardContianer.css)
* **.cardSection** - class for the wrapper for the container and the title and summary for each selection
* **.cardContainerTitle** - class for the title of a card section
* **.cardContainerSummary** - class for the summary of the container
* **.cardContainer** - class for the description of the container
* **.selectedState** - !!passed to card and styled in card
* **.textInput** - (styled in App.css)

### # Card Styles (src/Components/Card.css)
* **.card** - class for the card
* **.cardImage** - class for the image of the card
* **.cardValue** - class for the value of the card
* **.cardDescription** - class for the description of the card
* **.selectedState** - class for the selected items

### # File Input Styles (src/Components/FileInput.css)
* **.fileInputButton** - class for the label(button) to add files
* **.fileContainer** - class for the group of files
* **.file_upload** - style for input field for file input (the label is used as the button, input field opacity is set to 0
* **.infoSection** - (styled in App.css)

### # Price Styles (src/Components/Price.css)
* **#price** - id for the price section
* **#priceSymbol** - id for the price symbol
* **#priceValue** - id for the price
* **.infoSection** - (styled in App.css)

**No longer used, migrated into SelectionList and Additional Info Components**
_### # Quote Info Styles (src/Components/QuoteInfo.css)_
_* **#infoHeader** - id for the title for the quote info section_
_* **#addInfoText** - id for additional info text section _
_* **.textInput** - class for the text input field_
_* **.infoSection** - (styled in App.css)_

### # Quote Section Info Styles (src/Components/QuoteSection.css)
* **#quoteSection** - id for the quote info section

### # Selection List Styles (src/Components/SelectionList.css)
* **#infoHeader** - id for the title for the quote info section
* **#selectionList** - id for the ul of the SelectionList component
* **.sidenav** - class for the selection list container

### # User Input Styles (src/Components/UserInput.css)
* **#submitButton** - id to style the submit button
* **.textInput** - (styled in App.css)
* **.infoSection** - (styled in App.css)

