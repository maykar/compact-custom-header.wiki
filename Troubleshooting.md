Please, read through this guide and search the [HA forum thread](https://community.home-assistant.io/t/compact-custom-header) and [Github issues](https://github.com/maykar/compact-custom-header/issues?utf8=%E2%9C%93&q=) (open and closed) for your issue before posting to the forums or submitting an issue on Github.

Many issues are solved by clearing your cache and refreshing the page.

Be sure to read through the ["Important Notes"](https://github.com/maykar/compact-custom-header/wiki#important-notes) section of the Wiki and [@thomasloven's lovelace guide](https://github.com/thomasloven/hass-config/wiki/Lovelace-Plugins) is a great resource for solutions to common problems and installation of custom cards.

See the ["Breaking Changes"](https://github.com/maykar/compact-custom-header/wiki/Troubleshooting#breaking-changes) section for important changes you may have missed.

When posting issues here or on the forums always include:
* The browser you are using
* Home Assistant version
* The config & resources section of your Lovelace code for this card
* Any errors in the HA logs and in your browser’s Dev-Tools (F12) pertaining to this card

### Breaking Changes:

|Version|Date|Breaking Change|
|:-|:-|:-|
|1.0.2b9|Apr. 6 2019|The config options **“background _image” and “background_color”** have been replaced with just “background”, you can use the same options as before like background: "#000" or background: url('/local/image.jpg' , but can now do things like background: "#000 url('/local/image.jpg') right.
|1.0.0b0|Feb. 10, 2019|Complete rewrite of card. Card is now **"type: module"** and most config options have changed.
|0.2.8|Jan. 22, 2019|**Tab numbering** in config options now starts at 0 to match Lovelace URLs.

