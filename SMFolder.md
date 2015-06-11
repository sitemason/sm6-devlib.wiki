#Overview
SMFolder contains information relating to a particular Folder of the website.  SMFolders contain Tools (SMTools) and possibly other Folders (SMFolders) with another layer of Tools (and potentially more Folders).

In fact, the entire website itself is a Folder ($smCurrentSite or the "root folder") and, in the case where a website has only one level of navigation, $smCurrentFolder and $smCurrentSite are the same object.

#Methods

##getCopyright

Parameter | Value
--- | ---
**Declaration(string)** | getCopyright ()
**Return value** | The copyright setting's data
**Availability** | 6.0

###Information
Returns the copyright data, as set in the Folder's settings panel.