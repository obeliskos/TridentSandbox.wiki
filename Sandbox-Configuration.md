Trident Sandbox configuration is mostly done using the Storage Summary Dashboard which is available as a toolbar button within the ide.  These settings are on the Local Storage tab page within that dashboard and they can control and customize the ide and its behavior.

**cacheSamples **: "true"/"false". Setting this to 'true' forces the samples to be loaded from the appcache, otherwise it will load the latest from the live server.

**databaseAdapter **: "trident"/"memory"/"service"; Actual setting of this is recommended to be done via the 'adapter' tab of the dashboard

**databaseServiceLocation **: When using service adapter, this stores the base uri location where the services are hosted.

**errorPopups **: "true"/"false". Setting this to 'true' will show alertify notification messages when script errors occur.

**headerFont **: Font (name) to use for the Trident Sandbox caption text.

**headerText **: Here you can change the text which appears in the caption text of the Standard version page.

**headerTextWJS **: Here you can change the text which appears in the caption text of the WinJS page.

**ideMode **: "desktop"/"mobile".  Mobile mode displays only markup, script, or output areas, one at a time while 'desktop' mode can offers more variety for split views and simulataneous views.

**keybindXXX **: There are many settings which begin with 'keybind' and these represent features whose shortcut keys can be redefined.  Trident Sandbox uses shortcut.js so detailed descriptions of keycodes can be found at : http://www.openjs.com/scripts/events/keyboard_shortcuts/

**pendingChangesWarning **: "true"/"false". If you try to leave the Trident Sandbox IDE with pending changes in the editors, it will warn you that your changes will be lost if this setting is true.

**skipAutorun **: "true"/"false".  TridentSandbox provides a library unit system for storing reusable markup and/or script units.  If a script unit exists called 'autorun' it will be run on all IDE and Loader pages unless you set this skipAutorun setting to 'false'.

**useLinter **: "true"/"false". The Trident Sandbox (Codemirror) script editor supports linting by default.  Linting will analyze your code in real time and report on best practice warnings or errors it finds.  On large scripts this may slow down your editing so it can be turned off with this setting or the keybindToggleLint shortcut. 