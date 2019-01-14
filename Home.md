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

This section describes various action types used by the tracker API to communicate with your app and internally. It is important to note that each action is prefixed with "[vendorKey]". For Amplitude, for instance, tracking action types begin with "[amplitude]".

Actions are grouped by when they occur (page lifecycle) and their use.

### a. Setup Actions

These actions are used to fetch and initialize the Vendor SDK on the web page. Typically you won't need to use any of these actions as they are invoked automatically on page load.

To disable `LOAD_ANALYTICS` and `INIT_ANALYTICS` from triggering automatically, set  `preventAutoLoadInit: true` in `MiddlewareSettings`.

| Action Type | Trigger | Purpose |
|-------------|---------|---------|
| `LOAD_ANALYTICS` | On page load | Load Vendor SDK |
| `INIT_ANALYTICS` | On SDK load | Initialize Vendor SDK |

Actions `LOAD_ANALYTICS_DONE`, `INIT_ANALYTICS_DONE`, and `INIT_ANALYTICS_ERR` represent outcomes of processing these two actions: `LOAD_ANALYTICS`, `INIT_ANALYTICS`.


### b. Tracking Actions

These are the actions you'll be working with the most. Use these actions to report tracking activity in your app. If the action is invoked prior to SDK initialize, the requested action will be automatically queued by the `SET_PENDING_ANALYTICS_ACTION` action and later processed via `DISPATCH_PENDING_ANALYTICS_ACTIONS` on `INIT_ANALYTICS_DONE`.

| Action Type | Purpose |
|-------------|---------|
| `TRACK_ANALYTICS` | Track user and event properties. |
| `TRACK_ANALYTICS_WITH_STATE` | Track user and event properties from state. |

Actions `TRACK_ANALYTICS_DONE`, `TRACK_ANALYTICS_ERR` represent outcomes of processing the `TRACK_ANALYTICS` action.

### c. Tracking Controlling Actions

Use these actions to override default tracking behavior. On `localhost`, `PAUSE_ANALYTICS_TRACKING` is automatically triggered to prevent automatic logging of unnecessary events during code development. To turn on tracking on `localhost`, call `window.localhostTracking.on()` in your developer console. This will trigger the `RESUME_ANALYTICS_TRACKING` action.

Use `TERMINATE_ANALYTICS_USER_SESSION` to stop tracking activity for the current user.

| Action Type | Trigger | Purpose |
|-------------|---------|---------|
| `PAUSE_ANALYTICS_TRACKING` | On SDK initialize | Turn off tracking for localhost<br/>`window.localhostTracking.clear()` |
| `RESUME_ANALYTICS_TRACKING` | | Turn on tracking for localhost<br/>`window.localhostTracking.on()` |
| `TERMINATE_ANALYTICS_USER_SESSION` | | Sign out current user, generate new tracking session |

