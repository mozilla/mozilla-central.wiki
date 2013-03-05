# Implement Ambient light interface
##DOM event
* https://developer.mozilla.org/en-US/docs/DOM/DeviceLightEvent

##Bug 738465
* https://bugzilla.mozilla.org/show_bug.cgi?id=738465

##Reference commit
* https://hg.mozilla.org/integration/mozilla-inbound/rev/bbdf0f8c06a8
* https://github.com/mozilla/mozilla-central/commit/80373688868bdf578413d25b4c0d0e4263046e06

###Modified files
* `content/base/src/nsGkAtomList.h`
* `content/events/public/nsEventNameList.h`
* `content/events/public/nsIPrivateDOMEvent.h`
* `content/events/src/Makefile.in`
* `content/events/src/nsDOMDeviceLightEvent.cpp`
* `content/events/src/nsDOMDeviceLightEvent.h`
* `content/events/src/nsDOMEvent.cpp`
* `content/events/src/nsDOMEvent.`
* `content/events/src/nsEventListenerManager.cpp`
* `content/events/test/test_eventctors.html`
* `dom/base/nsDOMClassInfo.cp`
* `dom/base/nsDOMClassInfoClasses.h`
* `dom/interfaces/base/nsIDOMWindow.idl`
* `dom/interfaces/events/Makefile.in`
* `dom/interfaces/events/nsIDOMDeviceLightEvent.idl`
* `dom/system/nsDeviceSensors.cpp`
* `dom/system/nsDeviceSensors.h`
* `hal/HalSensor.`
* `hal/gonk/GonkSensor.cp`
* `js/xpconnect/src/dictionary_helper_gen.con`
* `mobile/android/base/GeckoAppShell.java`
* `mobile/android/base/GeckoEvent.jav`
* `mobile/android/base/GeckoHalDefines.java`
* `widget/android/nsAppShell.cpp`
* `widget/nsGUIEvent.`
* `xpcom/system/nsIDeviceSensors.idl`


##Questions

* "...all atoms used by gklayout; see nsGkAtoms for access to the atoms...". 

What do are atoms in this context?

* GK_ATOM() ?