#### doctype
|<sub>properties</sub>|<sub>action</sub>|
| :-: | :- |
|<sub>doctype</sub>|<sub>document type<br/>- associated with document type definition (dtd)<br/>- declares what dtd a document respect<br/>- required for websites</sub>|

```html
<!DOCTYPE html>
```

#### meta
|<sub>properties</sub>|<sub>action</sub>|
| :-: | :- |
|<sub>description</sub>|<sub>description of the page</sub>|
|<sub>keywords</sub>|<sub>list of comma-separated words that a user might search on to find the page<br/>- **noindex**: used if the page shouldn’t be added<br/>- **nofollow**: used if the page should be added in its results but not any pages it links to</sub>|
|<sub>robots</sub>|<sub>indicates whether search engines should add this page to their search results or not</sub>|
|<sub>author</sub>|<sub>defines the author of the page</sub>|
|<sub>pragma</sub>|<sub>prevents the browser from caching the page</sub>|
|<sub>expires</sub>|<sub>used to indicate when the page should expire (and no longer be specified)<br/>date must be specified</sub>|

```html
<!-- lives inside the <head> element and contains information about the webpage -->
<meta name=“description” content=“this is meta” />                                                                                                                 
```