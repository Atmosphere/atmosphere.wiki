By default, Atmosphere is using the unload event to unsubscribe and close its associated connection. If you want to do the same with beforeUnload, just do:
```js
Logic for those who want use beforeunload event
$(window).on("beforeunload", function() {
    $(window).trigger("unload.atmosphere");
});
```