### All style configuration is done in yaml/raw edit mode or from your [HA theme yaml](https://github.com/maykar/compact-custom-header/wiki/_new#theme-variables).
|NAME|DESCRIPTION|
|-|-|
|background_color|Change the header's background color. Uses any CSS that can be used with the CSS [background-color property](https://www.w3schools.com/cssref/pr_background-color.asp). This option must be set manually in yaml code (raw editor). Examples: `background_color: "#000"` or even `background_color: transparent`.
|background_image|Give the header a background image. Uses any CSS that can be used with the CSS [background-image property](https://www.w3schools.com/cssref/pr_background-image.asp). This option must be set manually in yaml code (raw editor). Examples: `background_image: url("paper.gif")` or even `background_image: linear-gradient(red, yellow)`.
|all_buttons_color|Set all buttons to one color. Acts as a fallback, if set to red and a button is set to blue with button_color then all buttons will be red except for that button.
|button_color|Set the color of a single button. See example below.
|all_tabs_color|Set all tabs to one color. Acts as a fallback, if set to red and one tab is set to blue with tab_color then all tabs will be red except for that one tab.
|button_color|Set the color of a single tab. See example below.
|notify_indicator_color|Sets the color of the new notification indicator.
|notify_text_color|Sets the color of the number of new notifications inside the indicator.
|active_tab_color|Sets the color of the current tab's icon.

### Notes on styling config:
* **You may use any [valid CSS for colors](https://www.w3schools.com/cssref/pr_text_color.asp).**
* **If using hex colors `#ffffff` be su`e to en`lose in quotes `"#ffffff"`.** ` **You ca` use styling in your exceptions as well and have seperate themes per user/device.**

### Ugly screenshot to illustrate. The code below the screenshot is what was used.
<img src="https://i.imgur.com/t6VMKHf.png" width="400px">

<details>
  <summary><b>Styling Example YAML:</b></summary>
  
```yaml
- type: 'custom:compact-custom-header'
  background_color: transparent # header background color
  background_image: url("https://goo.gl/M3Dsf2") # header background image
  all_buttons_color: green # color of all buttons unless set in button_color
  button_color:
    menu: rgb(255,192,203)
    notifications: yellow
    voice: white
    options: red
  all_tabs_color: red # color of all tabs unless set in tab_color
  tab_color:
    0: green
    1: red
    2: blue
  tab_indicator_color: yellow # indicator under current tab
  notify_indicator_color: "#00FFFF" # the notifications indicator
  notify_text_color: brown # number inside notifications indicator
  chevrons: false
  options: clock
  clock_am_pm: true
  clock_date: true
  clock_format: 12
  date_locale: en-gb
  main_config: true
```
</details>

## Theme Variables
You can also style CCH from your HA theme's YAML to make it easier to share and make it lighter on your lovelace config. All styling options are available with the exception of single tab colors. Options set in the config of the card will override these options.

<details>
  <summary><b>Theme Variables Example:</b></summary>
The color and image values are just examples. All options default to HA's default values if not set here or in config.

```yaml
  cch-background-color: transparent
  cch-background-image: url("https://goo.gl/M3Dsf2")
  cch-all-buttons-color: blue
  cch-button-color-menu: green
  cch-button-color-notifications: yellow
  cch-button-color-voice: black
  cch-button-color-options: red
  cch-all-tabs-color: red
  cch-tab-indicator-color: yellow
  cch-active-tab-color: blue
  cch-notify-indicator-color: "#00FFFF"
  cch-notify-text-color: brown
```
</details>