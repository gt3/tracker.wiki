Here are few resources to familiarize yourself with the tracker API:

# 1. Tracker Middleware API

Please refer to the quick start guide on the [readme](https://github.com/gt3/tracker). More content coming soon...

# 2. Controlling Tracking Behavior

This section describes the default tracking behavior and how to override it.

## Disable tracking for a specific user

For security or privacy purposes, tracking can be completely turned off for a given user using one of the two methods:

### a. Use VendorAPIOptions

For example, in [AmplitudeAPIOptions](https://github.com/gt3/tracker/blob/master/packages/vendor-amplitude/src/index.ts) setting `optOut=true` will disable tracking for the current user.

The way your app provides VendorAPIOptions is interesting. If you recall, the createTrackerStoreEnhancer accepts a function that returns a Promise<VendorAPIOptions>. This gives your app the control to load the necessary data (that determines optOut) before initializing the vendor API. Tracking actions dispatched before initialize will be saved in a buffer, and processed once the API is initialized.

### b. Dispatch PAUSE/RESUME action

At any give time, you can manually control the tracking behavior by dispatching `PAUSE_ANALYTICS_TRACKING` and `RESUME_ANALYTICS_TRACKING` actions.

## Development Mode

# 3. Actions Glossary

This section describes various action types used by the tracker API to communicate with your app and internally.

# 4. FAQ

- How
