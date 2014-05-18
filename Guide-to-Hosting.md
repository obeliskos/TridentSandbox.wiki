### Guide to Hosting Trident Sandbox

I host Trident Sandbox at my http://www.obeliskos.com/TridentSandbox site so that you don't have to.  If for some reason you would rather host your own Trident Sandbox web server, this guide should help provide a quick overview of the more specific changes needed.  There is no real 'server logic' other than the serving up of files for the client to process, so mime types are important, as is configuration of files which are served up.

### Hosting AppCache -vs- just plain Hosting :

It might be helpful to describe the AppCache configuration first.  If you are hosting this yourself, its quite possible that it is because you want to make changes to the source code/libraries yourself.  During active development, you may want to disable AppCache, or if your server is always available you may choose not to use AppCache at all.  In that case, to disable AppCache, edit the TridentSandbox.htm file and at the top of that file in the HTML tag, remove the manifest="appcache.mf" attribute from that tag.

If you decide to use AppCache, and you add additional files (such as adding new script or css references) you will need to modify the appcache.mf file to include those files into your offline app cache.  I set the file extension to mf because on IIS .manifest is already used for click-once deployment apps.  Because of this custom extension, you will need to add the mime type for .mf files to be 'text/cache-manifest' on your web server mime types.

### Mime Types :
Other Mime types may be needed for the font-awesome fonts to work properly, so to summarize all the Mime Types you might need to change here is a comprehensive list : 
* **.mf**   text/cache-manifest
* **.prg**  application/json   (This is needed for the samples browser to work correctly)
* **.eot**  application/vnd.ms-fontobject
* **.otf**  font/opentype
* **.woff** application/font-woff

The above works correctly for my web host and consumed by Internet Explorer 10/11, Firefox, etc.  

Fonts are a pain to work with in AppCache and to test them I download the appcache site, go immediately offline, and verify the fonts work.  To get the font-awesome fonts working I had to append fake query params to force their retrieval (lazy loaded?), however tinyMCE requires no fake query params (just the normal file name).  I don't exactly know why this is, but I believe for the fonts I have it works reliably with this appcache.mf configuration.

The filenames/pathnames in the appcache.mf file cannot contain spaces... you must convert all spaces to %20 which is a hex encoded space.

Also, if you use appcache and you add or remove many files you should update the progressAC() function in the TridentSandbox.htm main page so that the Downloading... (50%) calculation is based off the correct hardcoded number of files.  The only automated way of determining this is via an ajax call to get the manifest and parsing it and I did not wish to do that. 

### Troubleshooting : 
Troubleshooting AppCache issues is usually done via the client browser.  So if you are using Internet Explorer 10/11 you might hit the F12 key to open the developer tools and make sure the console tab is visible within that.  Then try to visit your appcache page and if (during the process of an appcache install) an error is encountered with a file, it will tell you the file it had trouble with here in the console.

If you have any questions you can also direct them to admin@obeliskos.com
