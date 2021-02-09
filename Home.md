# Welcome to the GarageForm wiki!
## # Style Guide

Each Component will have its own css file, page styles are done in the App.css file

### Body Styles
* **.container** - styles for containers for all sections (style in /src/Components/Container.css)
* **.cardContainer** - class for the card container (this is an additional class for the Container component)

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
* **.selectedState - !!passed to card and styled in card
* **.textInput** - class for the text input fields of a card

### # Card Styles (src/Components/Card.css)
* **.card** - class for the card
* **.cardImage** - class for the image of the card
* **.cardValue** - class for the value of the card
* **.cardDescription** - class for the description of the card
* **.selectedState** - class for the selected items

### # File Input Styles (src/Components/FileInput.css)
* **.infoSection** - additional class for the styling the container component
* **.fileInputButton** - class for the label(button) to add files
* **.fileContainer** - class for the group of files
* **.file_upload** - style for input field for file input (the label is used as the button, input field opacity is set to 0

### # Price Styles (src/Components/Price.css)
* **#price** - id for the price section
* **#priceSymbol** - id for the price symbol
* **#priceValue** - id for the price
* **.infoSection** - additional class for the styling the container component

### # Quote Info Styles (src/Components/QuoteInfo.css)
* **#infoHeader** - id for the title for the quote info section
* **#addInfoText** - id for additional info text section 
* **.infoSection** - additional class for the styling the container component
* **.textInput** - class for the text input field

### # Quote Section Info Styles (src/Components/QuoteSection.css)
* **#quoteSection** - id for the quote info section

### # User Input Styles (src/Components/UserInput.css)
* **#submitButton** - id to style the submit button
* **.infoSection** - additional class for the styling the container component
* **.textInput** - class for the text input field

Form Styles
* **.infoSection** - class for containers for the different sections
* **label** - element for the labels for the input fields
* **.textInput** - class for the text input sections
* **.addInfoText** - class for the additional info text input section (_also contains the .textInput class_)
* **#quoteInfoHeader** - id for the quote info header
* **ul** - element for the selection list

