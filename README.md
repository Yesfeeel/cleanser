![alt_tag](https://raw.githubusercontent.com/apasccon/OcrKing/master/Example/OcrKing/OcrKing.png)

# cleanser

[![Version](https://img.shields.io/cocoapods/v/OcrKing.svg?style=flat)](http://cocoapods.org/pods/OcrKing)
[![License](https://img.shields.io/cocoapods/l/OcrKing.svg?style=flat)](http://cocoapods.org/pods/OcrKing)
[![Platform](https://img.shields.io/cocoapods/p/OcrKing.svg?style=flat)](http://cocoapods.org/pods/OcrKing)

## Overview

**OcrKing** is a subclass of UITextField, written in Swift that makes really easy the ability to show an autocomplete suggestions list.   
You can decide wether to show the list as soon as the field is focused or when the user starts typing.   
You can also detects when the user stops typing, very useful when you can get a suggestion list from a remote server.   

**New Feature!**
Now you can make suggestions "inline", showing the first matched result as the placeholder (instead of the results list) and selecting it when the user touches the enter key.

------   
![alt_tag](https://raw.githubusercontent.com/apasccon/OcrKing/master/Example/OcrKing/OcrKing_Demo.gif)

## Requirements

* iOS 9

## Installation

OcrKing is available through [CocoaPods](http://cocoapods.org). To install
it, simply add the following line to your Podfile:

```swift
use_frameworks!

pod "OcrKing"
```

### Manual installation

Just import OcrKing.swift into your project

## Usage

### You can use it in the simplest way...

```swift
import OcrKing

// Connect your IBOutlet...
@IBOutlet weak var myOcrKing: OcrKing!

// ...or create it manually
let myOcrKing = OcrKing(frame: CGRectMake(10, 100, 200, 40))

// Set the array of strings you want to suggest
myOcrKing.filterStrings(["Red", "Blue", "Yellow"])
```
### ...or you can customize it as you want

```swift
// Show also a subtitle and an image for each suggestion:

let item1 = OcrKingItem(title: "Blue", subtitle: "Color", image: UIImage(named: "icon_blue"))
let item2 = OcrKingItem(title: "Red", subtitle: "Color", image: UIImage(named: "icon_red"))
let item3 = OcrKingItem(title: "Yellow", subtitle: "Color", image: UIImage(named: "icon_yellow"))
myOcrKing.filterItems([item1, item2, item3])

// Set a visual theme (OcrKingTheme). By default it's the light theme
myOcrKing.theme = OcrKingTheme.darkTheme()

// Modify current theme properties
myOcrKing.theme.font = UIFont.systemFontOfSize(12)
myOcrKing.theme.bgColor = UIColor (red: 0.9, green: 0.9, blue: 0.9, alpha: 0.3)
myOcrKing.theme.borderColor = UIColor (red: 0.9, green: 0.9, blue: 0.9, alpha: 1)
myOcrKing.theme.separatorColor = UIColor (red: 0.9, green: 0.9, blue: 0.9, alpha: 0.5)
myOcrKing.theme.cellHeight = 50

// Set specific comparision options - Default: .caseInsensitive
myOcrKing.comparisonOptions = [.caseInsensitive]

// Set the max number of results. By default it's not limited
myOcrKing.maxNumberOfResults = 5

// You can also limit the max height of the results list
myOcrKing.maxResultsListHeight = 200

// Customize the way it highlights the search string. By default it bolds the string
myOcrKing.highlightAttributes = [NSBackgroundColorAttributeName: UIColor.yellowColor(), NSFontAttributeName:UIFont.boldSystemFontOfSize(12)]

// Handle what happens when the user picks an item. By default the title is set to the text field
myOcrKing.itemSelectionHandler = {item, itemPosition in
    myOcrKing.text = item.title
}

// You can force the results list to support RTL languages - Default: false
myOcrKing.forceRightToLeft = true

// Show the list of results as soon as the user makes focus - Default: false
myOcrKing.startVisible = true

// ...or show the list of results even without user's interaction as soon as created - Default: false
myOcrKing.startVisibleWithoutInteraction = true

// Start filtering after an specific number of characters - Default: 0
myOcrKing.minCharactersNumberToStartFiltering = 3

// Force to show the results list without filtering (but highlighting)
myOcrKing.forceNoFiltering = true

// Explicitly hide the results list
myOcrKing.hideResultsList()

/**
* Update data source when the user stops typing.
* It's useful when you want to retrieve results from a remote server while typing
* (but only when the user stops doing it)
**/
myOcrKing.userStoppedTypingHandler = {
    if let criteria = self.myOcrKing.text {
        if criteria.characters.count > 1 {

            // Show the loading indicator
            self.myOcrKing.showLoadingIndicator()

            self.searchMoreItemsInBackground(criteria) { results in
                // Set new items to filter
                self.myOcrKing.filterItems(results)

                // Hide loading indicator
                self.myOcrKing.stopLoadingIndicator()
            }
        }
    }
}

// Handle item selection - Default behaviour: item title set to the text field
myOcrKing.itemSelectionHandler = { filteredResults, itemPosition in
    // Just in case you need the item position
    let item = filteredResults[itemPosition]
    print("Item at position \(itemPosition): \(item.title)")

    // Do whatever you want with the picked item
    self.myOcrKing.text = item.title
}

// Define a results list header - Default: nothing
let header = UILabel(frame: CGRect(x: 0, y: 0, width: acronymTextField.frame.width, height: 30))
header.backgroundColor = UIColor.lightGray.withAlphaComponent(0.3)
header.textAlignment = .center
header.font = UIFont.systemFont(ofSize: 14)
header.text = "Pick your option"
myOcrKing.resultsListHeader = header



```

### New feature: show the first matched result as placeholder (inline mode)

```swift
// Set the array of strings you want to suggest
myOcrKing.filterStrings(["Red", "Blue", "Yellow"])

// Then set the inline mode in true
myOcrKing.inlineMode = true
```

### New feature: autocomplete from, for example, a list of email domains

```swift
emailInlineTextField.inlineMode = true
emailInlineTextField.startFilteringAfter = "@"
emailInlineTextField.startSuggestingInmediately = true
emailInlineTextField.filterStrings(["gmail.com", "yahoo.com", "yahoo.com.ar"])
```

## Swift Versions

Swift 4 supported from 1.2.0 version.

Install v1.0.0 if you need to support Swift 2.3.

Install v1.0.2 and above if you want to support Swift 3.


## Demo

Check out the Example project.

## Author

Alejandro Pasccon, apasccon@gmail.com

## License

OcrKing is available under the MIT license. See the LICENSE file for more info.
