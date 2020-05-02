
..

soc:

ancil:
- docs
- bindings
- examples : tests
  - www features
  - build mechanisms
  - boilerplate, scaffolding
- %extensions

core:
- c / ++ (go, sh, make)
- gtk
- mac ns/wk
- win ole/??

%extensions:
- www dialogs
  - alert, confirm, prompt
  - file accepts : mime-types [from surf, chromium, ietf]
  - usermedia/etc permissions
- mshtml support
- packaging
  - www (b64, xxd)
  - app/sys
- i/o related
  - txary, input, form-ctrl : focus mgt
  - kbd : sys/reserved rel 
  - ime
  - axy/a11y
  - fonts  : availability, load timing
- read/write related
  - file/os ops (bridging)
  - www ops
  - storage [eg, safari 7-day expiry]
- sys win mgt
  - fullscreen
  - tray/bar integration
  - notifications
  - sys window bg/alpha
  - sys window chrome/decoration/opts : resize-targets, corner-radius, etc?
- diagnotic related
  - js console intercept/redirect
  - ua devtools avaiability & mgt
  - sys console interoperation
- qt-webkit ...
- installed browsers
- n-parallel browser / driver / etc
- backends
  - civet
  - quark
  - minimal ws [https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers]