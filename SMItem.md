#Methods

##getAccess

Title | Value
--- | --- 
**Declaration** | (string) getAccess ()
**Return value** | "public", "private", or "protected"
**Availability** | 6.0.13

###Information
Returns the Access setting as defined in Sitemason's administration interface.

##getAlternateSource

Title | Value
--- | --- 
**Declaration** | (string) getAlternateSource ()
**Return value** | The alternate source
**Availability** | 6.0

###Information
Returns the "alternate source" (or "Source/Outlet Name") value as defined in the Item's Details tab.

##getAlternateSourceURL

Title | Value
--- | --- 
**Declaration** | (string) getAlternateSourceURL()
**Return value** | The alternate source URL
**Availability** | 6.0

###Information
Returns the Alternate Source URL ("Source / Outlet URL") as defined in the Item's Details panel.

##getAlternateURL

Title | Value
--- | --- 
**Declaration** | (string) getAlternateURL ()
**Return value** | The alternate URL value
**Availability** | 6.0

###Information
Returns the "Alternate URL" (or "Article URL") value as defined in the Item's Details tab.

##getAuthorEmailAddress

Title | Value
--- | --- 
**Declaration** | (string) getAuthorEmailAddress ()
**Return value** | A string (email address)
**Availability** | 6.0

###Information
Returns the value for the "Author Email Address" property.

##getAuthorName

Title | Value
--- | --- 
**Declaration** | (string) getAuthorName ()
**Return value** | The author's name (string)
**Availability** | 6.0

###Information
Returns the Author Name property's value.

##getBody

Title | Value
--- | --- 
**Declaration** | (string) getBody ()
**Return value** | The body of the Item
**Availability** | 6.0

###Information
Returns the body field of the Item.  This is generally a lengthy string of HTML.

##getCreationTimestamp

Title | Value
--- | --- 
**Declaration** | (string) getCreationTimestamp ()
**Return value** | A timestamp (string)
**Availability** | 6.0

###Information
Returns the timestamp of when the Item was created in the following format:

YYYY-MM-DD HH:II:SS±HH

##getCurrentQuantity

Title | Value
--- | --- 
**Declaration** | (int) getCurrentQuantity ()
**Return value** | The current quantity on hand
**Availability** | 6.0

###Information
Returns the current quantity of the product (SMItem) on hand, as indicated in the Sitemason interface.  Generally this is only used when shouldTrackQuantity is enabled.

##getCustomFieldWithKey

Title | Value
--- | --- 
**Declaration** | (string) getCustomFieldWithKey (string)
**Parameters** | The custom field's key
**Return value** | The custom field's value
**Availability** | 6.0

###Information
Returns the Custom Field value for the given key.  For "Multi Row" interface items, this key will be a string.   For Sitemason 4/5 Custom Fields, simply pass an integer (which will be internally converted to a string) from 1-16 to retrieve the corresponding Custom Field. 

The Boilerplate template makes use of custom fields (with the key "vicePresidents") in conjunction with the interface's MultiRow content item.

##getEncodedTitle

Title | Value
--- | --- 
**Declaration** | (string) getEncodedTitle ()
**Return value** | A URL-friendly version of the Title property
**Availability** | 6.0.3

###Information
Returns the "encoded title" property, as defined by Sitemason.  This is an auto-generated, URL-friendly version of the title property.  It also includes the Item's ID, ensuring that the encoded title is unique to the Tool, even in the event that multiple Items share a title.

##getEndTimestamp

Title | Value
--- | --- 
**Declaration** | (string) getEndTimestamp ()
**Return value** | A timestamp (string)
**Availability** | 6.0

###Information
Returns the Item's end timestamp in the following format:

YYYY-MM-DD HH:II:SS

##getFile

Title | Value
--- | --- 
**Declaration** | (SMFile) getFile ()
**Return value** | An SMFile object
**Availability** | 6.0.3

###Information
Returns the file (SMFile object) associated with the Item.

##getFiles

Title | Value
--- | --- 
**Declaration** | (array) getFiles ()
**Return value** | An array of SMFile objects
**Availability** | 6.0

###Information
Returns an array containing all of the SMFile objects associated with the Item.

##getFormattedPrice

Title | Value
--- | --- 
**Declaration** | (string) getFormattedPrice (string)
**Parameters** | The currency to use
**Return value** | The Item's price, formatted for the given currency
**Availability** | 6.0.6

###Information
Returns the Item's price as a string (formatted for the given currency).  Accepted currencies are:

- USD: United States Dollar (default)
- GBP: Pound sterling
- EUR: Euro

Also, instead of one of the above three ISO currency codes, this method will accept the currency symbol that you wish to use.  Typically decimal HTML entities provide the most consistent results.

For the non-formatted price, see getPrice().  If you're entering a manual currency symbol as the parameter, enter it as an HTML entity (decimal).
```PHP
$price = $item->getPrice();
echo $price;
// 2  

$price = $item->getFormattedPrice(); 
echo $price; 
// $2.00  

$price = $item->getFormattedPrice('GBP'); 
echo $price; 
// £2.00  

$price = $item->getFormattedPrice('¥'); 
echo $price; 
// ¥2.00;  

$price = $item->getFormattedPrice('FK£'); 
echo $price; 
// FK£2.00;
```

##getImage

Title | Value
--- | --- 
**Declaration** | (SMImage) getImage ()
**Return value** | An SMImage object
**Availability** | 6.0

###Information
Returns the first SMImage object belonging to the Item (if one is defined).

```PHP
$image = $myItem->getImage(); 
$thumbnail = $image->getImageSizeWithKey('thumbnail');  

$src = $thumbnail->getURL(); 
$width = $thumbnail->getWidth(); 
$height = $thumbnail->getHeight(); 
$title = $image->getTitle();  

echo '<img src="'. $src .'" title="'. $title .'">';
```

##getLargeImageSize

Title | Value
--- | --- 
**Declaration** | (SMImageSize) getLargeImageSize ()
**Return value** | An SMImageSize object for the "large" image
**Availability** | 6.0

###Information
Returns an SMImageSize object representing the "large" image, as defined in the Item.

```PHP
$large = $tool->getLargeImageSize();
echo '<img src="'. $large->getURL() .'" title="'. $large->getTitle() .'" />';
```

##getLastModifiedTimestamp

Title | Value
--- | --- 
**Declaration** | (string) getLastModifiedTimestamp ()
**Return value** | A timestamp (string)
**Availability** | 6.0

###Information
Returns the timestamp of when the Item was last modified in the following format:

YYYY-MM-DD HH:II:SS±HH

##getLocation

Title | Value
--- | --- 
**Declaration** | (SMLocation) getLocation ()
**Return value** | An SMLocation object
**Availability** | 6.0

###Information
Returns the SMLocation object for the Item (if a location was defined).

```PHP
// print out the city property of the Item's location 
$location = $item->getLocation(); 
echo $location->getCity();
```

##getMaximumQuantityAllowedInCart

Title | Value
--- | --- 
**Declaration** | (int) getMaximumQuantityAllowedInCart ()
**Return value** | The maximum quantity allowed per order
**Availability** | 6.0.6

###Information
Returns an integer representing the maximum quantity of the item that the user is allowed to order (per order).

##getMetaDescription

Title | Value
--- | --- 
**Declaration** | (string) getMetaDescription ()
**Return value** | The meta description string, if entered
**Availability** | 6.0.16

###Information
Returns the SMItem-level meta description property.

##getMetaKeywords

Title | Value
--- | --- 
**Declaration** | (string) getMetaKeywords ()
**Return value** | The meta keywords property
**Availability** | 6.0.16

###Information
Returns the SMItem-level meta keywords property.

##getMinimumQuantityAllowedInCart

Title | Value
--- | --- 
**Declaration** | (int) getMinimumQuantityAllowedInCart ()
**Return value** | The minimum quantity of the item per order
**Availability** | 6.0.6

###Information
Returns an integer representing the minimum quantity of the item that the user is allowed to order (per order).

##getNextItem

Title | Value
--- | --- 
**Declaration** | (SMItem) getNextItem ()
**Return value** | An SMItem object
**Availability** | 6.0

###Information
Returns the next SMItem in the parent Tool's array (according to the sort order in the Tool).  Returns null if no next Item exists.

This method is useful for pagination purposes.

##getPreviousItem

Title | Value
--- | --- 
**Declaration** | (SMItem) getPreviousItem ()
**Return value** | An SMItem object
**Availability** | 6.0

###Information
Returns the previous SMItem in the parent Tool's array (according to the sort order in the Tool).  Returns null if no previous Item exists.

This method is useful for pagination purposes.

##getPrice

Title | Value
--- | --- 
**Declaration** | (float) getPrice ()
**Return value** | The price of the Item
**Availability** | 6.0.6

###Information
Returns the price of the Item, as defined in Sitemason.

This method returns the raw price (as a float).  If you want a formatted price (i.e. "$12.95"), look at [getFormattedPrice()](https://github.com/sitemason/sm6-devlib/wiki/SMItem#getformattedprice).

##getProductAttributes

Title | Value
--- | --- 
**Declaration** | (string) getProductAttributes ()
**Return value** | The product attributes
**Availability** | 6.0.9

###Information
Return the product attributes string, which while flexible (it is solely defined within the Sitemason interface by the administrator), is intended to be formatted according to FoxyCart's product attribute scheme.

##getProductAvailabilityMessage

Title | Value
--- | --- 
**Declaration** | (string) getProductAvailabilityMessage ()
**Return value** | The product availability message
**Availability** | 6.0.9

###Information
Returns the product availability message, which is defined in Sitemason for the product (SMItem).  While this can be used for any purpose at hand, it is intended to be used when shouldTrackQuantity is enabled and there are no products remaining in inventory (currentQuantity is zero).

```PHP
if ($myWidget->shouldTrackQuantity() && $myWidget->getCurrentQuantity() == 0) { 
	echo $myWidget->getProductAvailablityMessage(); 
	// prints something along the lines of, "Sorry, we're out!" 
}
```

##getProductCode

Title | Value
--- | --- 
**Declaration** | (string) getProductCode ()
**Return value** | The Item's Product Code
**Availability** | 6.0.6

###Information
Returns the Product Code for the Item, as set in the Sitemason administration interface.

##getSequence

Title | Value
--- | --- 
**Declaration** | (int) getSequence ()
**Return value** | The number of times the Item has been updated
**Availability** | 6.0.10

###Information
Returns an integer representing the number of times this Item has been updated.

##getShippingAndDiscountCategory

Title | Value
--- | --- 
**Declaration** | (string) getShippingAndDiscountCategory ()
**Return value** | The shipping/discount category
**Availability** | 6.0.6

###Information
Returns the Shipping/Discount Category as defined in the Sitemason administration interface.

##getStartTimestamp

Title | Value
--- | --- 
**Declaration** | (string) getStartTimestamp ()
**Return value** | A timestamp (string)
**Availability** | 6.0

###Information
Returns the Item's start timestamp in the following format:

YYYY-MM-DD HH:II:SS

##getSubtitle

Title | Value
--- | --- 
**Declaration** | (string) getSubtitle ()
**Return value** | The Item's subtitle property
**Availability** | 6.0

###Information
Returns the subtitle property for the Item.

##getSummary

Title | Value
--- | --- 
**Declaration** | (string) getSummary ()
**Return value** | The item's summary
**Availability** | 6.0

###Information
Returns the Item's summary value.

##getTags

Title | Value
--- | --- 
**Declaration** | (array) getTags ()
**Return value** | An array of SMTag objects
**Availability** | 6.0

###Information
Returns an array of all Tags (SMTags) associated with this Item.

##getTagsInTagGroupWithTitle

Title | Value
--- | --- 
**Declaration** | (array) getTagsInTagGroupWithTitle (string)
**Parameters** | The title of a Tag Group
**Return value** | An array of SMTag objects
**Availability** | 6.0

###Information
Returns an array of Tags (SMTag objects) representing the subset of Tags contained within a Tag Group (the Tag Group with the given title) that are associated with the Item.

##getThumbnailImageSize

Title | Value
--- | --- 
**Declaration** | (SMImageSize) getThumbnailImageSize ()
**Return value** | An SMImageSize object
**Availability** | 6.0

###Information
Returns the SMImageSize object representing the Thumbnail image as defined in the Item.

```PHP
$thumb = $tool->getThumbnailImageSize(); 
echo '<img src="'. $thumb->getURL() .'" title="'. $thumb->getTitle() .'" />';
```

##getTitle

Title | Value
--- | --- 
**Declaration** | (string) getTitle ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the "title" property of the Item.

##getTitlesOfTags

Title | Value
--- | --- 
**Declaration** | (array) getTitlesOfTags ()
**Return value** | An array of strings
**Availability** | 6.0

###Information
Returns an array of the title properties for each Tag assigned to the Item.

##getTitlesOfTagsInTagGroupWithTitle

Title | Value
--- | --- 
**Declaration** | (array) getTitlesOfTagsInTagGroupWithTitle (string)
**Parameters** | The "title" property of the Tag Group to query
**Return value** | An array of strings (Tag titles)
**Availability** | 6.0

###Information
This method is useful if you're looking for only the titles of the Tags assigned to this Item that are also in a given Tag Group (as opposed to full SMTag objects, which is what is returned by the `getTagsInTagGroupWithTitle()` method).

##getTool

Title | Value
--- | --- 
**Declaration** | (SMTool) getTool ()
**Return value** | An SMTool object
**Availability** | 6.0

###Information
Returns the tool (SMTool object) that this Item belongs to.

##getURL

Title | Value
--- | --- 
**Declaration** | (string) getURL ()
**Return value** | The URL of the Item
**Availability** | 6.0

###Information
Returns the URL of the Item within the website.  This URL will technically be the URL for this Item, presented within the detail view of the Item's Tool.

##getWeight

Title | Value
--- | --- 
**Declaration** | (float or integer) getWeight ()
**Return value** | The weight of the item
**Availability** | 6.0.6

###Information
Returns the weight of the Item as a number (float or integer), as defined in the Sitemason administration interface.

##getWindowTitle

Title | Value
--- | --- 
**Declaration** | (string) getWindowTitle ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the Window Title property data, as defined in the Tool's Settings panel.

```PHP
$title = $smCurrentTool->getWindowTitle();
echo '<title>'. $title .'</title>'; 
```

##hasTagWithTitle

Title | Value
--- | --- 
**Declaration** | (bool) hasTagWithTitle ()
**Return value** | A boolean
**Availability** | 6.0

###Information
Returns true/false depending on whether or not the Item contains a tag (SMTag) with the given title (the Tag's "title" property matches the given string).

##isApproved

Title | Value
--- | --- 
**Declaration** | (bool) isApproved ()
**Return value** | A boolean
**Availability** | 6.0.13

###Information
Returns true or false depending on whether or not the Item is approved for publication (rather than "pending").  Note: this method is only useful if you're working with Items retrieved from an API query, as all Items present within a website are, by default, approved (or else they would not be part of any Tool's Items set).

##isImportant

Title | Value
--- | --- 
**Declaration** | (bool) isImportant ()
**Return value** | A boolean
**Availability** | 6.0

###Information
Returns true/false based on whether or not the Item has been flagged as important, which is simply a flexible flag used for any purpose the website implementation might need.

##isLead

Title | Value
--- | --- 
**Declaration** | (bool) isLead ()
**Return value** | A boolean
**Availability** | 6.0

###Information
Returns true/false depending on whether or not the Item has been flagged as a "Lead Item," which is simply a flexible flag used for implementation purposes.

##isLive

Title | Value
--- | --- 
**Declaration** | (bool) isLive ()
**Return value** | A boolean
**Availability** | 6.0.13

###Information
Returns true or false depending on whether or not the Item is live.  Note: this method is only useful if you're working with Items retrieved from an API query, as all Items present within a website are live (or else they would not be part of any Tool's Items set).

##setLocations

Title | Value
--- | --- 
**Declaration** | (void) setLocations (array)
**Parameters** | An array of SMLocation objects
**Availability** | 6.0.10

###Information
Sets the Item's locations to the given value(s).  Note that while the Sitemason 6.0 interface and application support only one time per Item, future versions will support multiple times, hence why the parameter should be an array.

##setTimes

Title | Value
--- | --- 
**Declaration** | (void) setTimes (array)
**Parameters** | An array of SMTime objects
**Availability** | 6.0.3

###Information
Sets the Item's times to the given value(s).  Note that while the Sitemason 6.0 interface and application support only one time per Item, future versions will support multiple times, hence why the parameter should be an array.

```PHP
$timeParams = array('startTime' => '2013-08-14 09:00', 'endTime' => 2013-08-14 09:00);
$newSMTime = new SMTime($timeParams);
$myItem->setTimes(array($newSMTime));
```

##shouldPreventBackorder

Title | Value
--- | --- 
**Declaration** | (bool) shouldPreventBackorder ()
**Return value** | A boolean
**Availability** | 6.0.9

###Information
Returns a boolean depending on whether the Should Prevent Backorder option is selected for the Product (SMItem).

##shouldTrackQuantity

Title | Value
--- | --- 
**Declaration** | (bool) shouldTrackQuantity ()
**Return value** | A boolean
**Availability** | 6.0.9

###Information
Returns true or false, depending on whether the Should Track Quantity option is selected for this product (SMItem).
