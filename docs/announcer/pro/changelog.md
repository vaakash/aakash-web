---
title: Changelog
menu_order: 10
taxonomy:
    doc_category: wordpress-plugins
---

### 6.6
* PRO: Schedule announcements across multiple date and time ranges.
* Fix: Misc admin UI enhancements.
* Fix: Support for WordPress 7.2.

### 6.5
* PRO: Add different large- and small-screen messages.
* New: Added basic ARIA attributes to announcement containers, close buttons, and CTA links for improved accessibility.
* Fix: Screen-reader friendly labeling for dismiss and action controls.
* Fix: Hide announcements in legacy widgets preview.
* Fix: Support for WordPress 7.1.

### 6.4
* New: New location rules to target WooCommerce pages.
* Fix: Misc Admin UI enhancements.
* Fix: Support for WordPress 7.0.

### 6.3
* New: Option to start the ticker scroll from the middle of the screen.
* Fix: Optimized ticker animation for better performance.
* PRO: Countdown date time picker not working in some cases.

### 6.2
* New: Load JS only on pages where announcement is inserted.
* New: Option to position countdown timer to the left.
* Fix: Handle fetch timezone issue on some scenarios for countdown timer.

### 6.1
* New: Slide down effect on the page when announcement is shown.
* Fix: Close button is repositioned to not overlap content.
* Fix: Border radius is incorrectly set on the announcement bar.
* Fix: Adjust button margin on smaller screens.
* Fix: Ticker scroll overflows sometimes.
* PRO: User permission check for location rules ajax call.
* PRO: Handle headers already sent warning when setting cookie.
* PRO: Shortcode honors announcement active/inactive state.
* PRO: Prompt to remove multiple messages when Horizontal ticker is selected.

### 6.0
* PRO: Option to hide countdown timer elements.
* New: Location rule to target by WPML language.
* New: Location rule to target search page.
* New: Location rule to select all post statuses.
* Fix: Ticker scroll was abrupt when using images.
* Fix: Background image URL not set correctly.
* Fix: Added nonce to admin ajax call.

### 5.9
* PRO: Visitor condition rule to target by "Geo-location with timezone".
* PRO: Visitor condition rules to target by "User locale".
* Fix: Call to Action button supports relative URLs.
* Fix: Misc CSS enhancements to CTA button and message style precedence.
* Fix: Misc admin UI enhancements.
* Fix: New close, left and right arrow icons.
* Fix: PHP warnings at some places.

### 5.8
* New: Horizontal ticker feature.
* Fix: Font size and color of the bar is now strictly applied.
* Fix: Bar padding is adjusted when close button is enabled.
* Fix: `padding` key not found warning message.
* Fix: "Add new message" button did not work when visual editor was selected.

### 5.7
* New: Visual editor enabled for the announcement message.
* Fix: Padding value not honored.

### 5.6
* New: `nofollow` attribute can be added to buttons.
* New: Option to add a button to multiple messages at once.
* New: Options to assign buttons to 30 messages.

### 5.5
* Fix: Enhancements to input and output data sanitization.

### 5.4
* PRO: Duplicate announcement feature.
* New: Option to close announcement when a link inside message is clicked.
* Fix: Minor admin UI enhancements.

### 5.3

* PRO: Multiple messages feature.
* New: Option to set background image for the bar
* Fix: Moved "layout" options to a separate tab in the admin settings.
* Fix: Minor admin UI color enhancements.

### 5.2

* PRO: Visitor conditions - To match URL with a text.
* PRO: Visitor conditions - Based on no. of times an user has visited the site.
* PRO: Visitor conditions - Based on no. of times an user has logged in.
* New: "Custom" display option to open the announcement as needed using JS API.
* New: New option to add extra padding to the announcement bar.
* Fix: Apostrophe not saved when button text is CTA.
* Fix: jQuery exception when trying to add padding when admin bar is shown.
* Fix: Disable autocomplete for the schedule date picker.
* Fix: "Terms of post" criteria was not checking the post type.
* Fix: Minor enhancements to admin settings field.

### 5.1

* New: Announcement can be scheduled with time.
* New: Timezone can be selected for scheduling the announcement.
* New: A mini editor is included to add HTML to announcement message.
* New: Option to order announcement when they are stacked.
* Fix: Preview not working.
* Fix: Announcement message with slashes was not working in preview.
* Fix: Close icon now has a text on hover.
* Fix: Announcement reopens when display on page scroll is selected.

### 5.0

* New: Preview announcements before publishing.
* New: Can enter title/hover text for CTA buttons.
* New: Quick toggle switch to activate/deactivate the announcements.
* New: Custom taxonomies and terms can now be selected in location rules.
* New: Close announcement option upon clicking CTA button.
* New: Announcement message is switched to a plain text box rather than rich editor to avoid unwanted formatting.
* Fix: Undefined index `cta_buttons` upon saving the announcement with no buttons.
* Fix: Replace PHP constant `__class__` to `__CLASS__`.
* Fix: Issue with display on page scroll.
* Fix: Optimized responsiveness for smaller screens.
* New in Pro: Animation support for CTA buttons and announcement bar.
* New in Pro: Visitor conditions feature to target users.
* New in Pro: Shortcode support.
* New in Pro: Countdown timer.

### Haven't got the plugin yet ?

If you haven't downloaded the plugin yet, please visit the plugin homepage to purchase and download the plugin using the link below.

[Get PRO version](/wordpress-plugins/announcer/?utm_source=doc&utm_medium=changelog&utm_campaign=ancr-pro#pro) {.button}