Sometimes, when a page is accessed you want to perform some action. For instance, you might have a button that turns ON or OFF a led or a relay. Webbino has a mechanism for this, called *Page Functions*. It allows you to associate a function to a page, so that it gets called before the actual content is sent to the client.

The function can do anything, it has access to any parameters passed in the URL through the classic GET mechanism and it can even block the loading of the page, establishing an Access Control mechanism.

The *LedControl* example shows how to do all of this (except Access Control).

## Code
As usual, I will only comment about the differences with respect to *SimpleServer*. Please see [[First Steps]] and [[Replacement Tags]] for any clarifications.

```c
void ledToggle (HTTPRequestParser& request) {
	char *param;

	param = request.get_parameter (F("state"));
	if (strlen (param) > 0) {
		if (strcmp_P (param, PSTR ("on")) == 0) {
			ledState = true;
			digitalWrite (ledPin, LED_ACTIVE_LEVEL);
		} else {
			ledState = false;
			digitalWrite (ledPin, !LED_ACTIVE_LEVEL);
		}
	}
}

FlashFileFuncAssoc (indexAss, index_html_name, ledToggle);

FileFuncAssociationArray associations[] PROGMEM = {
	&indexAss,
	NULL
};
```

```c
webserver.associateFunctions (associations);
```