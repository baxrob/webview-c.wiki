## ...
- [[api_cf_ext]]
- repos, syncing
- [[os_ua_breakdown]]



## separation/s of concerns ? 

[ distilled from #168 and #305 ]

[ ~ : my near-term interests ]

### core: (small and smaller)
- c [++, build/sys/ci-related]
- "windowings" (ever in motion)
  - gnome/gtk
  - mac/nextstep/uikit/watchkit
  - win/ole/com/whatever-the-heck (x2 - ms/chrome edge)


### ancillary:
- %extensions [mechanism/pattern/protocol/schema/policy]
- ~ examples : tests
  - www features [es5]
  - build mechanisms
  - boilerplate, scaffolding
- docs
- bindings : pattern/s [what does swig.org not do?]


#### %extensions (mappings to [[x_api]]):
- www dialogs
  - ~ alert, confirm, prompt
  - ~ http auth
  - ~ file choose/download - accepts : mime-types [from surf, chromium, moz, iana]
  - ~ usermedia/etc permissions
- ~ mshtml api
- sys win mgt
  - ~ fullscreen
  - tray/bar integration
  - notifications [vs www]
  - bg/alpha
  - chrome/decoration/opts : resize-targets, corner-radius, etc?
  - ~ mswin top-bar color
  - mac menubar
- diagnotic related
  - ~ js console intercept/redirect
  - ua devtools availability & mgt
  - sys console interoperation
- read/write related
  - file/os ops (bridging)
  - ~ www ops [open/download location, defaulting]
  - www storage [eg, safari 7-day expiry.., [1]]
- ui i/o related
  - txary, input, form-ctrl : focus mgt
  - ~ kbd : re sys/reserved
  - ~ clipboard interactions
  - input method editor/s
  - loc/i18n/l10n
  - ~ axy/a11y wcag/aria
  - ~ fonts : availability, load timing [FontFace fallbacks]
  - ~ print()
  - drag/drop

- build and packaging
  - ~ www (b64, xxd, bundled/ing)
  - app/sys
    - wkwebkit vs policy
    - gnome schlock
    - win libs, policy

- backends
  - civet
  - ~ quark - http-get only
  - ~ minimal ws [2]
  - supercollider ?
  - janus, etc ?

- future "host UAs"
  - ios, android targets [mine cordova, etc..?]
  - qt-webkit, etc?
  - installed browsers [n-parallel test tool]
  - web-driver, moz, etc, headless ?
  - extensions-api[3] integrations ?


[1] https://www.chromium.org/for-testers/bug-reporting-guidelines/uncaught-securityerror-failed-to-read-the-localstorage-property-from-window-access-is-denied-for-this-document

[2] https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers

[3] https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API


