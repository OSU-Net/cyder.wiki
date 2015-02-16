Enabling Django Debug Toolbar is kind of a pain.

First, in `settings.local`, be sure that `'debug_toolbar.middleware.DebugToolbarMiddleware'` is in your `MIDDLEWARE_CLASSES`. The other config stuff should already be included, but just to be safe you might check that the following code is in your `settings.local`.

```python
def custom_show_toolbar(request):
    # Always show toolbar, for example purposes only.
    return True
DEBUG_TOOLBAR_PANELS = (
    'debug_toolbar.panels.version.VersionDebugPanel',
    'debug_toolbar.panels.timer.TimerDebugPanel',
    'debug_toolbar.panels.settings_vars.SettingsVarsDebugPanel',
    'debug_toolbar.panels.headers.HeaderDebugPanel',
    'debug_toolbar.panels.request_vars.RequestVarsDebugPanel',
    'debug_toolbar.panels.template.TemplateDebugPanel',
    'debug_toolbar.panels.sql.SQLDebugPanel',
    'debug_toolbar.panels.signals.SignalDebugPanel',
    'debug_toolbar.panels.logger.LoggingPanel',
    'debug_toolbar.panels.profiling.ProfilingDebugPanel',
)
DEBUG_TOOLBAR_CONFIG = {
    'INTERCEPT_REDIRECTS': False,
    'SHOW_TOOLBAR_CALLBACK': custom_show_toolbar,
    'HIDE_DJANGO_SQL': False,
    'TAG': 'div',
    'ENABLE_STACKTRACES' : True,
}
```

Next, launch cyder and open it in your browser. Because of a class name conflict, the toolbar will not immediately display. The quickest way to resolve this is to right click and go into your web browser's dev console (usually found under the name "inspect element", it's also usually available under some kind of developer menu. Hamburger menu->"Developer"->"Inspector" in Firefox, Hamburger menu->"More tools"->"Developer tools" in Chrome. Both Firefox and Chrome also display this pane with the shortcut Ctrl-Shift-I.)

The element you're looking for is at the bottom of the page. It is a top level div after the `footer` div, with class `load`. Inside this div should be a style element, script element, and a div with id `djDebug`. Select the outermost div with class `load` and delete the class from the element. Now the toolbar should be visible.