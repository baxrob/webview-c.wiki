
### 20180702

#160

zserge/webview/issues/#160

> Webview is almost one year old, and so far I have received a vast amount of positive feedback  . But you may have noticed that the development has been slowed down - I have relocated and found a new job, so I'm now mostly a weekend contributor. But I'm pretty sure this project will remain successful if we carefully set the right goals.
> 
> Webview is a small simple project, and size/simplicity is one of its biggest advantages. Small projects are easy to understand, easy to maintain, easy to contribute to.
> 
> With this in mind I have to make a decision that webview will remain small and never will become a full-featured alternative to Electron (but don't be disappointed too soon!). Webview should support extensions to let other developers adjust it to their needs. Probably not in the sense of DLL plugins, but in a way how https://suckless.org do it.
> 
> Let's think about the scope of webview project. As I can tell from the feedback, the primary use case is making GUI apps with web technologies and native languages behind the UI (such as Go, Rust, C++, Python etc). To make a web UI we need a native OS window and a full sized child view in it, which is a webview. Next, we should provide a way to interact with JS code inside the webview from the
> native language and we are done. That's webview project core. No bells and whistles.
> 
> **Summing up:** Most of the UI-related issues will be closed as wontfix. Some functionality will be removed. Some APIs will be changed. But don't be scared.
> 
> Webview core is a single header C99 file and it's very convenient for making bindings, because not many people today are happy to write a full-featured GUI app in C. I plan to freeze the API as we reach 1.0 version, so if you have a favourite programming language - please write bindings for webview library and publish them, it should be easy for you to maintain the bindings once they are written and the core API is stable. Some of you might remember my intention to include all bindings in the same core repo, but unfortunately I have to take my words back, because I now believe it would be much more beneficial for both parties to separate core repo from the bindings repositories. I will still be glad to provide any help to the bindings writers and I will include every link to every bindings at the top of README so that new users would immediately follow to your repo and read the documentation/instructions there. If possible - please link back to the core repo, not for cross-promotion, but to help people find the C source code behind the bindings and submit corresponding issues here.
> 
> **Summing up:** I will maintain C, C++ and Go bindings. The rest of the languages are very much welcome, but should be in separate repos.
> 
> Another brilliant idea by @Boscop was to let people embed webview into their own native windows. This will become a public API soon. App writer will be able create a native window of his taste (with transparency, menu, round corners, tray, other child views etc) and let webview library inject webview into it. This will keep the core library small and gives the developers full control over their windows. By default webview will create its own simple native window and will expose its "handle" so that app developers could still customize it (e.g. resize programmatically, minimize, hide, get window title etc).
> 
> Of course it will require each developer to write window code for all three OSes. So if you have written something - please make it a single-header library compatible with webview and let us know about your solution. It can be an issue, or we can maintain a wiki page with all such "patches" listed, so if another person gets into the same problem - the solution will always be at hand.
> 
> I will remove fullscreen API from the webview and convert that into an extension to show how it could look like. Also, if some extensions are very much used by the majority of the app writers - there is a chance they will be included in the main repo, but as separate files.
> 
> One such file will be `webview_dialog.h`, which will decouple dialog API from the core webview API.
> 
> The only window-related API left in the core library will be `webview_set_title`, because it's used by every single app anyway.
> 
> Some bigger extensions such as tray or notifications can probably be implemented as external libraries (for example see https://github.com/zserge/tray) and they will work as long as they share the main loop with webview library.
> 
> **Summing up:** It will be possible to inject webviews into custom native windows. Also, native window handle will be exposed by the core library so you can customize it further. Developers can write and share their "native window extensions" to bring more functionality to the native window.
> 
> Let's make it more specific. We are going towards v1.0 milestone when we can freeze the API. I will mark the current version as `0.1.0` tag to indicate the fragility of its API. I will change the APIs to expose/provide native window handle and remove functionality that can be achieved by native window
> extensions (e.g. fullscreen API and window color APIs).
> 
> For the long-term roadmap I would like to see implemented:
> 
> * ~WKWebView on MacOS (hopefully, for 1.0 milestone)~
> * ~Better RPC between native code and JS in C/C++ (without using external dependencies such as json parsers)~
> * ~CEF browser engine support (already got it working on Linux, build system is the biggest pain) - WONTFIX, out of scope~
> * ~Edge browser engine support (help wanted)~
> * Android and iOS support (again, build system is the biggest question)
> * Better build system for Go (to build/test/pack apps without writing custom bash scripts)
> * Better CMake support (I find cmake totally counter-intuitive so I am afraid I can't make it much better than it is now)
> * Dialogs should support file extension filter, default file name, support multiple files, maybe more dialog types should be provided - since it's an extension now it can be expanded a little bit without bloating the core library.
> * Tests, tests, tests.
> 
> **But what is more important - webview should remain small to be maintainable.** If you have a use case that can be resolved by writing some additional header file and/or Go file - please open an issue, attach your code and probably close it, so that other users could follow your steps.





### 20200106

zserge/webview/#305

> # webview design proposal and roadmap
>
> TLDR: modern C++ as a primary language, no IE, JSON RPC for native function bindings, prebuilt DLLs for Windows, plans for webview org.
> 

> The goal of the webview project is to create a common HTML5 UI abstraction layer for the most widely used platforms.
> 


> ## Platforms
>
> Supported platforms must include, but not limited to:
> 
> * Currently supported Ubuntu LTS
> * Currently supported macOS
> * Currently supported Windows
> 
> Support for Android or iOS is still unclear, but might be possible and is highly desirable.

- mine cordova
  - also for win/mac api and pkg foo

> 
> The library can be seen as a collection of three types of API:
> 
> * application (app process and main UI loop)
> * native window (create/resize/set title/set color/...)
> * browser engine (open URL, execute JS, call native code JS).
> 
> For the sake of simplicity and forward-compatibility with mobile platforms, only a single native window per app process is supported. For those, who have more complex use cases and the need of multiple windows there are two options: spawn a process per window and let them talk to each other via IPC, or create an external app loop on your own, then create as many native windows as you need and pass them into webview constructor. Passing a native window handle into webview constructor allows infinite customizations of the window without bloating an API. However, in this the developer is in charge of managing such native windows. The library will only provide an embedded webview widget.
> 
> With this in mind, the following window toolkits should be supported: GTK (Linux and maybe other platforms), Cocoa (macOS) and Win32 (Windows).
> 
> For each window toolkit there exists at least one corresponding browser engine. For GTK and Cocoa it's Webkit. For Win32 it's either MSHTML (aka IE), or EdgeHTML (since Windows 10), or Edge/Chromium (Windows 7/10, but needs to be installed separately as of now).
> 
> I suggest to drop the support of MSHTML, since it's not only hard to maintain, but also hard to use, as it does not match the expectations of a modern web developer.
> 
> Also, I suggest to be opinionated and provide a graceful fallback for the platforms with more than one supported browser engine. For Windows that would mean using Edge/Chromium (if available), or falling back to EdgeHTML on Windows 10. On Windows 7 an error message should be displayed.
> 
> If at some point Edge/Chromium becomes the default in Windows 10 - we will drop the support of EdgeHTML.
> 
> For Android and iOS it will be native webkit engine, but it's not clear yet about the implementation details.
> 


> ## languages
>
> The core repo, as before, will support C/C++ and Go. For other languages bindings are always welcome! Bindings will remain in separate repos. Go is the only exception due to its weird nature and historical reasons.
> 
> The primary language is C++11. C wrapper is provided as well, and it's the one used in Go bindings (via cgo).
> 
> Webview remains a single-header, header-only library. For GTK/Cocoa it can be just included in your C/C++ code and compiled in a fairly simple manner. GCC, Clang and cl.exe are suppoted.
> 
> Go is very opinionanted in its choice of compilers for cgo. That's why on Windows it's safer to build webview as a DLL and link that. DLL will be stored in the repo and always available. This means, webview apps no longer can be distributed as a single executable on Windows. They must contain these additional DLLs. Fortunately, there are bundlers that can unpack executable and its dependencies on the fly, so if you really need this single-exe feature - you can get it, just not out of the box.
> 


> ## ci, build, tests
>
> We must continiously ensure that webview can be built on all platforms and that its functionality is still there. Github actions is used for CI pipeline, replacing travis and appweyor.
> 
> No build system is provided. For Go no build system is needed, we expect the package to be go-gettable. For C and C++ we really need to compile and run a single file with tests. One can automate this on his own for each platform, if he wants to develop the webview core. For C/C++ users I expect them to copy `webview.h` into their source tree and use the existing build system. Required compiler and linker flags are documented in the source code.
> 
> If at some point we will need a proper build system - we will add it. But for now I'd prefer to now start this cmake vs make vs meson vs ... talk. A build system for a single file application can be bootstrapped within a minute.
> 
> Most of the tests are written in C++. C and Go tests exist, too, but only to ensure the compatibility. Functional tests are in C++. Also, linters and code formatters should be run during the CI.
> 
> On Linux and macOS a single shell script performs all the builds, runs the tests etc. In addition, once launch `webview_test.cc` and `main.cc` as shell scripts (i.e. `sh webview_test.cc`) - this will compile and run the binaries on-the-fly.
> 
> On Windows, a batch script is used instead. The script uses msbuild.exe to compile a DLL, and to build+run the tests.
> 


> ## webview.exe
>
> It makes sense to provide a pre-compiled executable that can load arbitrary JS/HTML/CSS, load requested DLLs/.so and has some FFI to call native functions. In this way the whole desktop app can be written in JS plus any low-level landugage of preference, and bundled without any build steps or need to install any unrelated tools.
> 
> Something like love2d does should work well.
> 
> It's still a proposal, we need to estimate the complexity and the demand on this.
> 


> ## window API
>
> * create window: should optionally enable debug console window, or receive a native window handle to reuse. This allows caller to prepare window on its own (use transparency, or control the app loop externally and let webview only manage browser engines inside the existing native windows).
> * destroy window
> * resize window
> * set window title
> 
> Obviously, app main loop would include an infinite run() API and an API to dispatch(cb) a callback to be executed on the UI thread.
> 
> That's all for now. In future, we may think of adding color/transparency support and other customizations.
> 
> Support for dialogs, tray, menus is beyond the scope for now and most likely can be implemented as separate header files and separate Go subpackages after v1 is released.
> 


> ## webview API
>
> * navigate(url) should open an URL in the webview. URL can be a regular http/https URL, or a data URI where HTML code is embedded in the URI itself.
> * exec(js) should execute JS asynchonously in the webview.
> * init(js) should add JS to be executed every time webview opens a new page.
> 
> Additionally, a native callback should be provided to be executed whenever JS calls `window.external.invoke()`.
> 


> ## bi-directional communications
>
> JSON RPC is used to build proper asynchronous bi-directional communications on top of exec(), init() and window.external.invoke(). Proper language-specific bindings can be built on top of that.
> 


> ## politics
>
> Let's play democracy, although it's not a hot trend anymore. I suggest to:
> 
> * Finish v1.0.0 with the minimal viable set of features, but proving that it's posisble to have a common webview abstraction for desktop and maybe even mobile.
> * Then, create an org.
> * Everyone who makes at least 2 PRs is added as a maintainer to the org.
> * Every 6 months I open an issue asking all maintainers to confirm their will to remain maintainers. It's absolutely voluntairly and nobody is forced to continue, if the interest in this project is lost.
> * All 3rd-party bindings that webview maintainers consider high-quality are suggested to be moved into the org.
> * For the first year since v1.0.0 I keep the right to single-headedly add/remove maintainers, accept/decline PRs etc. Democracy needs time to grow up.
> 
> To me, this sounds like a good plan for the project to go on, as long as the community finds it useful, without depending on a single grumpy opinionated developer, as it is now.
> 


> ## state of things
>
> All core APIs seems to be done for all platforms (linux, macOS, Windows 10). Please, have a look.
> 
> I would be glad to hear any feedback about the branch `webview-x`, and if someone feels confident to become a maintainer at this point - please let me know.



