#Methods

##getCaption

Title | Value
--- | --- 
**Declaration** | (string) getCaption ()
**Return value** | The caption
**Availability** | 6.0

###Information
Returns the data in the caption field.

##getFilename

Title | Value
--- | --- 
**Declaration** | (string) getFilename ()
**Return value** | The filename
**Availability** | 6.0

###Information
Returns the filename and extension of the file.

```PHP
// if $file's URL is http://www.mydomain.com/certificate.pdf  
$filename = $file->getFilename; 
echo $filename;  
// prints "certificate.pdf" 
```

##getURL

Title | Value
--- | --- 
**Declaration** | (string) getURL ()
**Return value** | The URL of the file
**Availability** | 6.0

###Information
Returns a URL for the file.

```PHP
$url = $file->getURL();
echo '<a href="'. $url .'">Download</a>'; 
```