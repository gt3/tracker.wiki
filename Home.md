Here are few resources to familiarize yourself with the tracker API:

# 1. Tracker Middleware API

Please refer to the quick start guide on the [readme](https://github.com/gt3/tracker). More content coming soon...

# 2. Control Tracking Behavior

This section describes the default tracking behavior and how to override it.

## Disable tracking for a specific user

For security or privacy purposes, tracking can be completely turned off for a given user using one of the two methods:

### a. Use VendorAPIOptions

For example, in [AmplitudeAPIOptions](https://github.com/gt3/tracker/blob/master/packages/vendor-amplitude/src/index.ts) setting `optOut=true` will disable tracking for the current user.

The way your app provides VendorAPIOptions is interesting. If you recall, the createTrackerStoreEnhancer accepts a function that returns a Promise<VendorAPIOptions>. This gives your app the control to load the necessary data (that determines optOut) before initializing the vendor API. Tracking actions dispatched before initialize will be saved in a buffer, and processed once the API is initialized.

### b. Dispatch PAUSE/RESUME action

At any give time, you can manually control the tracking behavior by dispatching `PAUSE_TRACKING` and `RESUME_TRACKING` actions. Use respective actions creators: `pauseTracking` and `resumeTracking`.

## Development Mode

In development mode (on localhost), Tracker will pause tracking activity before API initialize call to prevent unnecessary tracking. To override this behavior, you can use a back door. 

In Chrome developer tools:

- `window.localhostTracking.on()` - resume tracking for localhost
- `window.localhostTracking.clear()` - pause tracking for localhost
- `window.localhostTracking.status()` - current tracking status

# 3. Actions Glossary

This section describes various action types used by the tracker API to communicate with your app and internally. It is important to note that each action is prefixed with: `[Core.Tracker]`.

## `LOAD`

## `INIT`

## `TRACK`

## `TRACK_WITH_STATE`

## `PAUSE_TRACKING`

## `RESUME_TRACKING`

---

## Internal Actions (generally originating from the middleware)

## `DISPATCH_PENDING_ACTIONS`

## `LOAD_DONE`

## `INIT_DONE`

## `INIT_ERR`

## `TRACK_DONE`

## `TRACK_ERR`

## `SET_PENDING_ACTION`

## `BUFFERED_ACTIONS`

# 4. Vendor SDK Integration (tbd)

