* console.log(safari.application.activeBrowserWindow.tabs[0].url);
* https://developer.apple.com/library/content/documentation/Tools/Conceptual/SafariExtensionGuide/DistributingYourExtension/DistributingYourExtension.html


### To send a message to an extension bar or global HTML page from an injected script, the script dispatches the message to the tab proxy:
safari.self.tab.dispatchMessage("heyExtensionBar","this is krish");

