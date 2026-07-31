[v1.11.5](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.11.5)

_July 31st - 2026_

* Added optional task preservation for notification interactions (configurable via Legacy Mode), allowing existing application tasks to be resumed instead of always being recreated.
* Improved deep link handling and reduced visual transition artifacts during notification launches.

[v1.11.4](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.11.4)

_July 3rd - 2026_

* Added function to get the opt in/out tracking state

[v1.11.3](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.11.3)

_June 25th - 2026_

* Added function to opt in/out from tracking
* Fixed URL redirect logic to return the first valid URL after redirection

[v1.11.2](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.11.2)

_March 20th - 2026_

* Offload cache initialization from main thread

[v1.11.1](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.11.1)

_March 13th - 2026_

* Changed default implementation of onNotificationInteraction to launch an ACTION_VIEW intent for the URL instead of opening it in a Browser

[v1.11.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.11.0)

_December 15th - 2025_

* Improved image support in notifications

[v1.10.5](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.10.5)

_October 21st - 2025_

* Added an implementation of the CorruptionHandler for DataStore local cache

[v1.10.4](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.10.4)

_July 14th - 2025_

* Updated the SDK and sample app for Android 16

* Updated deprecated code usage

* Removed unneeded resources

[v1.10.3](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.10.3)

_April 30th - 2025_

* Fixes a crash that would happen if the MasterKey would get corrupted

[v1.10.2](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.10.2)

_April 16th - 2025_

* Caught an exception that could appear upon receiving a notification when there is no API key

[v1.10.1](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.10.1)

_April 4th - 2025_

* Fixed a race condition in the local caching that could cause a crash at initialisation time

* Fixed a crash when reinitialising the SDK in the same session

[v1.10.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.10.0)

_March 24th - 2025_

* Updated dependencies

* Migrated from `EncryptedSharedPreferences` to `DataStore Preferences`

* Added a new method that allows tracking a user by both `customerId` as well as `email` at the same time, `storeId` is still present as an optional parameter

* Updated README.md

[v1.9.1](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.9.1)

_March 3rd - 2025_

* Updated `processAppLink` method to take in optional parameters `domain` & `regex`

* Updated README.md

[v1.9.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.9.0)

_January 16th - 2025_

* Send a push token refresh event when app sent to background, with a frequency of once a week

* Updated libraries and build tools

* Updated README.md


[v1.8.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.8.0)

_December 3th - 2024_

* Add store identifier tracking capabilities

* Updated README.md


[v1.7.1](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.7.1)

_June 19th - 2024_

* Synchronize write operations to the Shared Preferences

* Catch and log errors when writing to Shared Preferences

* Updated README.md


[v1.7.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.7.0)

_June 5th - 2024_

* Update firebase library to version 24.0.0

* Set allowBackup to false on Sample App

* Updated README.md


[v1.6.2](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.6.2)

_February 22nd - 2024_

* Log Notification Received event for ReactNative

* Updated README.md


[v1.6.1](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.6.1)

_November 8th - 2023_

* Bugfixing

* Updated README.md


[v1.6.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.6.0)

_September 4th - 2023_

* Security updates
    * Migrated to Encrypted Shared Preferences
    * Removed Sample App's google-services.json from public repo
    * Added Update Security Provider implementation on Sample App

* Updated README.md


[v1.5.1](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.5.1)

_July 31st - 2023_

* Fixed SDK reinitialization

* Updated README.md


[v1.5.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.5.0)

_May 17th - 2023_

* Added support for SDK reinitialization

* Updated README.md


[v1.4.2](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.4.2)

_March 1st - 2023_

* Fixed error handling on getting redirect url process

* Allow http URLs to be processed

* Updated README.md


[v1.4.1](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.4.1)

_February 3rd - 2023_

* Fixed Notification trampoline

* Added support for Android 13 Push Notification Permission

* Update Gradle files from Groovy to Kotlin

* Updated README.md


[v1.4.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.4.0)

_November 16th - 2022_

* Added id property to OmetriaBasket object

* Added variantId to OmetriaBasketItem object

* Update library in-line method documentation

* Deprecated wishlist events methods

* Updated README.md


[v1.3.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.3.0)

_July 28th - 2022_

* Added support for setting Notifications Channel Name

* Updated README.md


[v1.2.3](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.2.2)

_June 10th - 2022_

* Updated Deep Link Action URL validation handling

* Added flag immutable on Pending Intents

* Updated README.md


[v1.2.2](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.2.2)

_February 4th - 2022_

* Added support to allow React Native to send the version of the SDK when flushing events

* Updated sample application

* Updated README.md

* Updated compileSdkVersion to 31

_Warning: This release requires `compileSdkVersion 31`_


[v1.2.1](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.2.1)

_October 12th - 2021_

* Added functionality to expose content received in notifications from Ometria

* Updated sample application with new functionality of the SDK

* Updated README.md


[v1.2.0](https://github.com/Ometria/ometria.android_sdk/releases/tag/1.2.0)

_August 20th - 2021_

* Handle deep links (App links) and implement support for retrieving redirect URLs

* Remove automatic Screen View Event

* Add color customization for push notifications