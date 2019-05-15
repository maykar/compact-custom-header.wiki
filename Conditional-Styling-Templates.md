# Conditional Styling Templates

You can use JavaScript for complex conditional styling of header background, tabs, and buttons.
Tabs and buttons can style `icon`, `color`, and `display` (display will `show` or `hide` buttons or tabs).

Formatting is VERY important here.

Example:
```yaml
- type: custom:compact-custom-header
  main_config: true
  conditional_styles:
    template:
      - background: >  # Style the header's background can use CSS colors or background images.
          if (entity["input_boolean.living_room"].state == "off") "#000";
          else if (entity["input_boolean.living_room"].state == "on") "url('/local/bg.jpg')";
      - tab:
          3:  # Number of the tab to style.
          - icon: >  # MDI icon for tab or button.
              if (entity["device_tracker.galaxys8"].state == "home") "mdi:account";
              else "mdi:account-off";
          - color: >  # MDI icon for tab or button.
              if (entity["device_tracker.galaxys8"].state == "home") "blue";
              else if (entity["device_tracker.galaxys8"].state == "not_home") "#ffffff";
      - tab:
          1:
          - display: >  # Show or hide buttons or tabs.
              if (entity["media_player.living_room"].state == "off") "hide";
              else if (entity["media_player.living_room"].state == "playing") "show";
      - button:
          menu:  # Button to style. `menu`, `notifications`, `options`, or `voice`.
            - icon: >
                if (entity["device_tracker.galaxys8"].state == "home") "blue";
                else if (entity["device_tracker.galaxys8"].state == "not_home") "#ffffff";
```