Tracking comments methods:
- [livequery](https://github.com/hazzik/livequery ) - not compatible with jQuery 3
- [jQuery.initialize](https://github.com/pie6k/jquery.initialize) tracks only comments inserted into a document.
- Event DOMNodeInserted is depreciated, but working at least in chrome.

Current method: [jQuery.initialize](https://github.com/pie6k/jquery.initialize) + DOMNodeRemoved for the case when comments are removed from a document.



  