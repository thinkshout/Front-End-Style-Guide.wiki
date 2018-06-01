## Skip Link
- [ ] The main body of the site should have an id of `id="main-content"`.

_Why: This is the default skip link in Drupal, but if you don't add the id anywhere it's useless._


## Identify Roles of Page Regions
Each section should have an h2. You can add visibility-hidden if needed, but that way the screen reader can navigate down the page and get the outline of content. Key regions should be identified with the appropriate `role=..." value.
_Why: Screen readers can navigate the screen by roles/regions or headings. This creates a user friendly map of the page. [Tell me more about Landmarks](https://www.w3.org/TR/wai-aria-practices-1.1/examples/landmarks/banner.html)_

- [ ] The search area should have the attribute `role="search"`.
```
<form role="search"> 
  <input type="search" aria-label="search text" size="20"> 
  <input type="submit" value="Search""> 
</form> 
```
- [ ] Header: `role="header"`

- [ ] Banner: `role="banner"`
```
<div role="banner">
  <h1>page title identifying website<h1>
  .... banner content.... 
</div>
```
- [ ] Navigation: `role="navigation"`
```
<div role="navigation">

  <h2>title for navigation area<h2>

  <ul>
    <li><a href="page1.html">Link 1</a></li>
    <li><a href="page2.html">Link 2</a></li>
    <li><a href="page3.html">Link 3</a></li>
    <li><a href="page4.html">Link 4</a></li>
    .....
  </ul>
</div>
```
- [ ] Sidebars: `role="complementary"`
- [ ] Footer (including copyright, contact info, etc): `role="contentinfo"`


### Links
Search icons, Close (X) buttons, mobile menu icons, and anything that is a link, but not using an `<a>` tag should include:
- [ ] `tab-order="0"` [Tell me more about tab order](https://webaim.org/techniques/keyboard/tabindex)
- [ ] `role="button"`
- [ ] title or aria-label, ie: `aria-label="close the search form"`. No need for "link to..." The screen reader will say the word "link".
- [ ] have both hover states and focus states 

If you use “Read more”, add clarity with a title, such as: `title="read more about {{ title-of-section }}`
Avoid vague link text such as: click here, link, more, or info.
```
a {
  color: black;
  
  &::hover,
  &::focus { color: blue; }
}
```

_Why: This allows someone tabbing through the site to access the button, and a screen reader will treat it like a button even without the button or `<a>` tag._
- [ ] Icon links should have


## Header
- [ ] Each page has one `h1`
- [ ] The site logo should have an alt tag that makes sense. 
_Recommendation: `alt="Lehigh Valley Health Network logo"`_

## Forms
- [ ] All form inputs have labels

## Search
- [ ] Using the tab button only, I can access the search form and exit it if I decide to get back to the main site.


## Media
### Images
- [ ] All images have alt text that describes the content. No need for "image of..." or "picture of..."

### Videos and Slideshows
- [ ] All have to be able to be paused, stopped, and hidden.  
- [ ] Captions are required. 
- [ ] Slideshows have pause buttons and focusable indicators left and right.


## Navigation
### Mobile Menu
Using the tab key only I can:
- [ ] Enter the mobile menu and access all links
- [ ] Exit the mobile menu without clicking a link

### Dropdowns
Using the tab key only I can:
- [ ] Navigate through all dropdowns
Sample of an Accessible dropdown menu: 

## Tables
- Add a table caption.
- Mark row and column headings using the ‘scope’ attribute (scope=“col” or “row”)

```
<table>
    <caption>Monthly Budget</caption>
    <thead>
        <tr>
            <th scope="col">Month</th>
            <th scope="col">Amount Earned</th>
            <th scope="col">Amount Spent</th>
            <th scope="col">Amount Saved</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            - <th scope="row">January</th>
            <td>$2500</td>
            <td>$1500</td>
            <td>$500</td>
        </tr>
        <tr>
            <th scope="row">February</th>
            <td>$2700</td>
            <td>$1500</td>
            <td>$700</td>
        </tr>
    </tbody>
</table>
```



