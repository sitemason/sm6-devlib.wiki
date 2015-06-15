#Methods

##getAlt

Title | Value
--- | --- 
**Declaration** | (string) getAlt ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the data in the "alt" field of the Picture tab.

##getCaption

Title | Value
--- | --- 
**Declaration** | (string) getCaption ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the data in the "Caption" field of the Picture tab.

##getCopyright

Title | Value
--- | --- 
**Declaration** | (string) getCopyright ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the data in the "Copyright" field in the Picture tab.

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
**Return value** | A string
**Availability** | 6.0

###Information
Returns the filename of the file.

##getFileSize

Title | Value
--- | --- 
**Declaration** | (int) getFileSize ()
**Return value** | An integer
**Availability** | 6.0

###Information
Returns the size of image (file) in bytes.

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
**Return value** | An SMItem object
**Availability** | 6.0

###Information
Returns the SMItem that the image belongs to.

##getTitle

Title | Value
--- | --- 
**Declaration** | (string) getTitle ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the data in the "Title" field in the Picture tab.

##getURL

Title | Value
--- | --- 
**Declaration** | (string) getURL ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the URL to the original (source) image that was uploaded via the Picture tab.
