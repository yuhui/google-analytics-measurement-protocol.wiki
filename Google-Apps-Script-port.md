# Background

This package has been ported to a version that is compatible with Google Apps Script. The resulting Google Apps Script library works in the same way as the Python package, and so its architecture is also inspired by [Google Analytics' analytics.js library](https://developers.google.com/analytics/devguides/collection/analyticsjs/).

## Naming conventions

JavaScript convention is to use camelCase with variable and function names. So in this library, you would use `sendPageview` instead of `send_pageview`.

## Function arguments

Since JavaScript does not allow for optional arguments, the functions have been changed to accept only one argument: a key-value object. The keys are the same as the ones specified in the Python package (though using camelCase names).

# Instructions

## Adding to your project

1. In your Apps Script project, add this library's script ID: `1B93txRHrrgbzqNvDWrYe6UnEa8rbb4NULjdjKGKZAF3Ksa7wA3ZriR-c` (or project key: `M74AHOTSF-3b6lM-0vfnm58tILCH4r83t`).
2. (optional) Rename the library name to `GoogleAnalyticsMeasurementProtocol`.
3. Choose the latest version of the library.

## Usage

```
// assuming that you have included the library as "GoogleAnalyticsMeasurementProtocol".
var params = {
  propertyId: 'UA-12345-6'
};
var ga = GoogleAnalyticsMeasurementProtocol.create(params);

// set common fields
var fields = {
  userId: 'abc123'
};
ga.set(fields);

// send data
ga.sendPageview('/page', 'domain.com');
ga.sendEvent('menu', 'click', 'about');
```