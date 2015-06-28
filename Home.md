Welcome to the TridentSandbox wiki!

This wiki is intended to complement the in-app help system at : 
http://www.obeliskos.com/TridentSandbox/docs/Welcome.htm

The goal of Trident Sandbox is to be a cross platform IDE for anything from testing out certain web snippets to creation of small apps for personal use or to possibly share with other Trident Sandbox users.

Work on the project may now be cross platform as well.  While I am utilizing Visual Studio 2013 Community Edition with Web Essentials for web bundling, I now support gulp for equivalent minification and concatefication.  

You might run Trident Sandbox from : 
* Its original hosted webpage at : http://www.obeliskos.com/TridentSandbox
* Downloaded and run of local filesystem
* Downloaded and hosted on you own webserver
* Run with node webkit for even more functionality/permissions.

The advantages over most similar on-line sandboxing tools are that Trident Sandbox can run offline using an HTML appcache and can fully utilize indexeddb to store your programs in client storage, making the environment similar to a client side development environment.  Additionally I expose an inspectable "sandbox" object which contains a hierarchy of functions and variables for controlling the environment itself.