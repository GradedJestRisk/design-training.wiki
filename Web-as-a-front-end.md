# Web as front-end

## 1993: Mosaic (first browser)

The web was initially design to display documents, usually static one. There was therefore no need for a page partial reload: the content was not expected to change. Searching documents in a large collection involved some data entry, provided by form (data input and button). Web site were provided by static html delivery server, acting upon GET requests.

## 1995

When dynamic display of information was asked for, in traditional-document websites like newspaper, manual editing of html index was tiring and prone to errors. The move was to store some data in the database, and use a script language, embedded in containing html source code, that would call the database and generate html source ode, and include it on the containing html source code. The resulting html code was a hmtl page, ready to be send back to the broswer to be displayed. The original containing source code was a kind of template. One such script language is PHP (PHP: Hypertext Preprocessor).

UI code (hmtl) and other code (DB and business logic domain - php) were mixed together, and the browser was a dumb display. The browser would not do anything else than load a page upon user request, when he typed and URL on clicked on an hyperlink.

At that time, network ressources were scarce, thus expensive, and to change a bit of information on browser (say for a newspaper, display a breaking news), you had no choice to :
- wait for the user to refresh the page;
- transfer back the full page content (a roundtrip).

## 1996

Iframes tried to solve this by splitting a browser window into separate zones, which can be updated separately. Typical zone where menus. This enable web sites to initially load static content, and then upon user entry in forms, querying the web server and display the result in another iframe.

1998: AJAX solve this in another way, by decoupling data exchange and UI exchange. Data are what is supposed to changed, say the price on stock exchange. First, hmtl page would be queried on the server, containing UI. Then, data would be queried, anytime, form server in a dedicated format (not HTML, rather XML and JSON afterwards). 

When user then user acted upon the page, the page can query the server for data and render only the modified page zone. Such move went further by doing it asynchronously: user doesn't have to perform any action for this to happen, as for polling stock exchange values, say each minute.

This involved a need for a dedicated language, such as javascript. 

The move would be complete when the front-end (UI templates and UI display logic) would move to a dedicated web server, and the data storage and business rules move to what is now called an API, exchangind no more html, only JSON).
