Messaging
`notificationClick` is not being fired
Old versions of Firebase messaging and Safari will prevent this event from propagating to other listeners, so you need to define the listener before the event listener is registered. See https://github.com/firebase/quickstart-js/issues/102 
`notificationClick` events not firing in service workers
WebKit bug: https://bugs.webkit.org/show_bug.cgi?id=268797
Device restart suppresses notifications
PWA doesn’t open with correct URL passed from notification
`notificationClick` doesn’t fire in the service worker.
https://bugs.webkit.org/show_bug.cgi?id=268797
(Old versions) 	`notificationClick` listener gets overridden if defined after FCM initialization
Define before initialization
See: [quickstart-js#102](https://github.com/firebase/quickstart-js/issues/102)
Service worker event listeners don’t trigger if the app is opened from the home screen.
WebKit bug (fixed): https://bugs.webkit.org/show_bug.cgi?id=252544
See: [#7309](https://github.com/firebase/firebase-js-sdk/issues/7309)
Issues using modular bundles
There are limitations to ESM imports in SW, so just use compat packages until support for ESM improves across all browsers (there is some progress in Chrome, but SW registration has to change inside FCM SDK code).