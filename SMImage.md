#Methods

##getAlt

Title | Value
--- | --- 
**Declaration** | (string) getAlt ()
**Return value** | The Image's alt field data
**Availability** | 6.0

##getCaption

Title | Value
--- | --- 
**Declaration** | (string) getCaption ()
**Return value** | The Image's caption field data
**Availability** | 6.0

##getCopyright

Title | Value
--- | --- 
**Declaration** | (string) getCopyright ()
**Return value** | The Image's copyright field data
**Availability** | 6.0

##getCreationTimestamp

Title | Value
--- | --- 
**Declaration** | (string) getCreationTimestamp ()
**Return value** | A string (ISO 8601 date format)
**Availability** | 6.0

###Information
Returns the timestamp of when the file was created in Sitemason.  The timestamp returned will be in ISO 8601 format.

##getFilename

Title | Value
--- | --- 
**Declaration** | (string) getFilename ()
**Return value** | The Image's filename
**Availability** | 6.0

##getFileSize

Title | Value
--- | --- 
**Declaration** | (int) getFileSize ()
**Return value** | The size of the Image in bytes
**Availability** | 6.0

##getImageSizeWithLabel

Title | Value
--- | --- 
**Declaration** | (SMImageSize) getImageSizeWithLabel (string)
**Parameters** | A string
**Return value** | A SMImageSize object
**Availability** | 6.0

###Information
Returns the SMImageSize object belonging to the image whose label property is equal to the given string.

##getKey

Title | Value
--- | --- 
**Declaration** | (string) getKey ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the Image's key.  At the moment, Sitemason supports only one Image key: "image1" (since there is currently only one Image per Item).  Assigning multiple Images per Item will be supported in the future, with each of those Images supporting a unique key.

See the overview of Sitemason Image Management for further details on SMImage vs. SMImageSize.

##getParentItem

Title | Value
--- | --- 
**Declaration** | (SMItem) getParentItem ()
**Return value** | The SMItem object to which the Image belongs
**Availability** | 6.0

##getTitle

Title | Value
--- | --- 
**Declaration** | (string) getTitle ()
**Return value** | The Image's title field data
**Availability** | 6.0

##getURL

Title | Value
--- | --- 
**Declaration** | (string) getURL ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the URL to the original (source) image that was uploaded via the Picture tab.
