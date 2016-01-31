The extension once installed will periodically check the availability of a list of URLs.

To detect network outage, a list of reference sites is used.

# UI
## Browser Action Button
This is the main UI element, visible on the browser toolbar.

By changing its icon, it show the status of the URLs that are watched.
When pressed, it gives the possiblity to go to the settings page of the extension.

# Settings
Settings can be reached from the chrome://extensions or by clicking the extension icon on the toolbar.

There are two input boxes on the settings screen. Each input box contains a list of lines.
Every line has the following format:
`<AlphaNumeric Key><Pipe characher><Valid URL>`

e.g.:
GOOGLE|https://google.com

The first box contains a list of Reference URLs. If any of them can be reached, the extension will assume network connectivity in general is working OK.

The second box is a list of URLs (with the same format as above). These are the URLs that actually need to be watched. If any of them goes down, the extension will trigger an alert.

# Install
