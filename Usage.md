## New Tab/Current Tab

Redirection can be done in either new tab or current tab. For original design, redirection in new tab is reserved to allow users to see the chain of redirections.

## Prompt Badge

While a redirection happens, the redirected page will prompt a ```Redirected by URL Auto Redirector``` badge.

We are considering to allow users to decide whether allow the badge occurs or not.

## Rules Setting

```Source```, ```Destination``` and ```RegExp``` are critical for a rule.

While ```RegExp``` is checked, URL Auto Redirector will parse ```Source``` and ```Destination``` using regular expression, following JavaScript RegExp engine. For more information about regular expression, check [https://developer.mozilla.org/en/docs/Web/JavaScript/Guide/Regular_Expressions](https://developer.mozilla.org/en/docs/Web/JavaScript/Guide/Regular_Expressions).

Otherwise, it would be a whole-word matching.

Hint: Protocols(e.g. ```http://```) cannot be omitted.

## Preset Rules
We have several preset rules as default. You might add your own rule in the option page.

We encourage users to share rules by ```Export``` ```Import``` rules.

And we receive orders for adding your awesome rules in preset rules list. See [contributing](#contributing).

## Compatibility
Current version has been tested on Chrome 64-bit, version 44 through 51, both on Mac OS and Windows.

Theoretically, Chrome for Linux should be okay.