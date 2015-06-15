#Methods

##getAlt

Title | Value
--- | --- 
**Declaration** | (string) getAlt ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the alt property of the Image Size's parent.  This method is present simply for convenience, since the user could alternately use a combination of the getImage() method and then a corresponding getAlt() method on that resulting SMImage.

##getCaption

Title | Value
--- | --- 
**Declaration** | (string) getCaption ()
**Return value** | The caption 
**Availability** | 6.0

###Information
Returns the caption property of the Image Size's parent.  This method is present simply for convenience, since the user could alternately use a combination of the getImage() method and then a corresponding getCaption() method on that resulting SMImage.

##getCopyright

Title | Value
--- | --- 
**Declaration** | (string) getCopyright ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the copyright property of the ImageSize's Image.  This method is present simply for convenience, since the user could alternately use a combination of the getImage() method and then a corresponding getCaption() method on that resulting SMImage.

##getFileSize

Title | Value
--- | --- 
**Declaration** | (int) getFileSize ()
**Return value** | An integer
**Availability** | 6.0

###Information
Returns the size (file size) in bytes for the given Image Size.

##getHeight

Title | Value
--- | --- 
**Declaration** | (int) getHeight ()
**Return value** | An integer
**Availability** | 6.0

###Information
Returns the height of the Image Size in pixels.

##getImage

Title | Value
--- | --- 
**Declaration** | (SMImage) getImage ()
**Return value** | An SMImage object
**Availability** | 6.0

###Information
Returns the parent SMImage object for the Image Size.

##getLabel

Title | Value
--- | --- 
**Declaration** | (string) getLabel ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the label property of the Image Size.  Currently, Sitemason only supports two Image Sizes with the following labels: "main" and "thumbnail."  The sizes of each of these Image Sizes are set in the Sitemason CMS interface.  In the future, other custom Image Sizes (with custom labels) will be supported.

##getTitle

Title | Value
--- | --- 
**Declaration** | (string) getTitle ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the title property of the Image Size's parent.  This method is present simply for convenience, since the user could alternately use a combination of the getImage() method and then a corresponding getTitle() method on that resulting SMImage.

##getURL

Title | Value
--- | --- 
**Declaration** | (string) getURL ()
**Return value** | A string
**Availability** | 6.0

###Information
Returns the URL for the Image Size.

##getWidth

Title | Value
--- | --- 
**Declaration** | (int) getWidth ()
**Return value** | An integer
**Availability** | 6.0

###Information
Returns the width of the Image Size in pixels.

