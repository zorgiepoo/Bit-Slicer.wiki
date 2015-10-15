##Flash Games

Most of the time, for integers, one has to search for the desired value multiplied by 8. For example, if my score in a Flash game is 200, I will type in 200*8 in the value field and perform the search (Bit Slicer will be evaluate this to 1600 automatically). This just has to do with how Flash games store data.

##Target Choice

Web browsers may host Flash or other plug-ins in a separate process than the main application. For example, for Safari one may have to select the target as "WebKitPluginHost" or "Flash Player"". Chrome, on the other hand, creates a new process per tab so you have to pick the correct corresponding one.

##System Integrity Protection (SIP)

Starting from OS X 10.11 (El Capitan) or later, because of a security feature Apple introduced called [System Integrity Protection](https://en.wikipedia.org/wiki/System_Integrity_Protection), Bit Slicer can no longer be used to target Safari.

The easiest way to work around this is to use another web browser like Chrome or Firefox instead. For more advanced users that know how to disable SIP (not recommended), see [this issue](https://github.com/zorgiepoo/Bit-Slicer/issues/17) for how to toggle Bit Slicer's filtering.