"jquery.depend" is a jQuery plugin. This plugin provides following features. 

 * browser detection.
 * platform detection.
 * resolution of browser dependency.

This plugin use 'window.navigator.userAgent' string, when detect user's browser and platform.

Example:  

    var message = $.depend({
                        on: $.browser.is('msie') && $.browser.version.isOrLess(8),
                        exe: function () {
                            return 'Your browser is MSIE, and version is or less 8.0.'
                        }
                    }, {
                        // This code is default action.
                        exe: function () {
                            return 'Other browser.'
                        }
                    });
    
    // This "alert" show message according to browser and browser version.
    window.alert(message);


API documentation
----------------------------


