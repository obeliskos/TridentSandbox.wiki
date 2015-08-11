As of version 2.1.2, Trident Sandbox supports Node Webkit.  This allows you to run the ide within the webkit browser with access to node runtime within it.

By default (with node webkit in your operating system path), you should be able to navigate to the root of Trident Sandbox in a terminal/console and run it using : 

```
nw .
```

Other alternatives might be to zip the contents of the directory into a zip file and rename it to have a .nw extension.  You might then run the packaged environment using : 

```
nw TridentSandbox.nw
```

Finally you might even concatenate the node webkit executable with the nw/zip file and distribute it as an executable program using instructions contained here : https://github.com/nwjs/nw.js/wiki/How-to-package-and-distribute-your-apps

