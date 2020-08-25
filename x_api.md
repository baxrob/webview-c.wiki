
très beau

```
typedef void *webview_t;


WEBVIEW_API webview_t webview_create(int debug, void *window);

WEBVIEW_API void webview_destroy(webview_t w);

WEBVIEW_API void webview_run(webview_t w);

WEBVIEW_API void webview_terminate(webview_t w);


WEBVIEW_API void webview_dispatch(
    webview_t w, 
    void (*fn)(webview_t w, void *arg), 
    void *arg
);

WEBVIEW_API void *webview_get_window(webview_t w);

WEBVIEW_API void webview_set_title(webview_t w, const char *title);

#define WEBVIEW_HINT_NONE 0  // Width and height are default size
#define WEBVIEW_HINT_MIN 1   // Width and height are minimum bounds
#define WEBVIEW_HINT_MAX 2   // Width and height are maximum bounds
#define WEBVIEW_HINT_FIXED 3 // Window size can not be changed by a user

WEBVIEW_API void webview_set_size(
    webview_t w, int width, int height, int hints
);


WEBVIEW_API void webview_navigate(webview_t w, const char *url);

WEBVIEW_API void webview_init(webview_t w, const char *js);

WEBVIEW_API void webview_eval(webview_t w, const char *js);

WEBVIEW_API void webview_bind(
    webview_t w,
    const char *name,
    void (*fn)(
        const char *seq,
        const char *req,
        void *arg
    ),
    void *arg
);

WEBVIEW_API void webview_return(
    webview_t w,
    const char *seq,
    int status,
    const char *result
);
```
