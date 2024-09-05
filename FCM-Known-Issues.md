# Known Issues

## FCM in iOS Progressive Web Apps (PWAs)

There are several known issues with notifications in iOS PWAs:
 - `subscribe` contains an empty payload [#8356](https://github.com/firebase/firebase-js-sdk/issues/8356)
 - Unexpected unregistration from notification subscription [#8010](https://github.com/firebase/firebase-js-sdk/issues/8010)
 - `onBackgroundMessage` triggering in the foreground [#8002](https://github.com/firebase/firebase-js-sdk/issues/8002)
 - Notification click opens the app the the incorrect URL [#7698](https://github.com/firebase/firebase-js-sdk/issues/7698)
 - Service worker event listeners don’t work if the app is opened from the home screen [#7309](https://github.com/firebase/firebase-js-sdk/issues/7309)

For all of these issues, many users believe that these are related to a WebKit bug that we have not been able to reproduce: [Bugzilla - notificationclick events in serviceworkers not firing](https://bugs.webkit.org/show_bug.cgi?id=268797). We are actively monitoring the status of this bug, and will update all threads if we believe it has been fixed.

There is one other bug that we believe to be unrelated to the others, where restarting an iOS device causes notifications to be suppressed until the app is opened again #8444.
