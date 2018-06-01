## Globally
The main body of the site should have an id of `id="main-content"`.
_**Why:** This is the default skip link in Drupal, but if you don't add the id anywhere it's useless._


Anything that is a link, but not using an `<a>` tag should include tab-order="0" and role="button"
_**Why** This allows someone tabbing through the site to access the button, and a screen reader will treat it like a button even without the button or <a> tag. _


## Header

The site logo should have an alt tag that makes sense. 
_Recommendation: `alt="Lehigh Valley Health Network logo"`_


## Search
The search area should have the attribute role="search"

_**Why** Screen readers can navigate the screen by roles/regions. _