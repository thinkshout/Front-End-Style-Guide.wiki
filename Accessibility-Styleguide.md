## Globally
The main body of the site should have an id of `id="main-content"`.

Anything that is a link, but not using an `<a>` tag should include tab-order="0" and role="button"
**Why** This allows someone tabbing through the site to access the button, and a screen reader will treat it like a button even without the button or <a> tag. 

**Why:** This is the default skip link in Drupal, but if you don't add the id anywhere it's useless.

## Header

The site logo should have an alt tag that makes sense. 
Recommendation: `alt="Lehigh Valley Health Network logo"`


## Search
The search area should have the attribute role="search"

**Why** Screen readers can navigate the screen by roles/regions. 