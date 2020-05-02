
..

separation/s of concerns:

core: (small and smaller)
- c [++, go, build/sys/ci-related]
- "windowings" (ever in motion)
  - gnome/gtk
  - mac/nextstep/uikit/watchkit
  - win/ole/com/whatever-the-heck


ancillary:
- %extensions
- docs
- examples : tests
  - www features
  - build mechanisms
  - boilerplate, scaffolding
- bindings [what does swig not do?]


%extensions:
- www dialogs
  - alert, confirm, prompt
  - file choose/download - accepts : mime-types [from surf, chromium, ietf]
  - usermedia/etc permissions
- mshtml api
- sys win mgt
  - fullscreen
  - tray/bar integration
  - notifications [vs www]
  - bg/alpha
  - chrome/decoration/opts : resize-targets, corner-radius, etc?
- diagnotic related
  - js console intercept/redirect
  - ua devtools avaiability & mgt
  - sys console interoperation
- read/write related
  - file/os ops (bridging)
  - www ops [open/download location, defaulting]
  - www storage [eg, safari 7-day expiry..]
- packaging
  - www (b64, xxd, bundled/ing)
  - app/sys
- ui i/o related
  - txary, input, form-ctrl : focus mgt
  - kbd : re sys/reserved
  - input method editor/s
  - axy/a11y
  - fonts  : availability, load timing
- qt-webkit ...
- installed browsers
- n-parallel browser / driver / etc
- backends
  - civet
  - quark
  - minimal ws [https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers]