List of features used to search Web archived images

### Page features - relative to the Web page that contains the image
* pageURL - URL of the Web page
* pageTstamp - timestamp of the web page, i.e. the date where the web page was crawled 
* pageTitle - the <title> text of the web page
* pageURLDigest - sha-256 digest of the pageURL string
* pageImages - total number of images that the web page contains
* pageHost - host of pageURL
* pageProtocol - protocol of pageURL
* pageURLTokens -a string containing pageURL split by non alpha numeric characters

### Image features 
* imgSrc - the src attribute of the image
* imgTitle - the title attribute of the image
* imgAlt - the alt attribute of the image
* imgLongDesc - the longdesc attribute of the image
* imgWidth - width of the image
* imgHeight - height of the image
* imgMimeType - mime type of the image
* imgSrcBase64 - a thumbnail of the image in base 64
* imgDigest - a sha-256 digest of the image 
* imgSrcTokens - a string containing imgSrc split by non alpha numeric characters

### Global features 
* collection - name of the crawl that obtained the image
