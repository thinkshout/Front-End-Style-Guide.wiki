[See codepen example](https://codepen.io/svinkle/pen/aEVwWd)
```
<h1>Accessible Dropdown Menu</h1>

<!-- Navigation -->
<nav class="menu" id="a11y-menu" aria-label="Main menu">

    <ul class="nav level-1 list-reset" aria-hidden="false">
        <li class="has-subnav" aria-haspopup="true">
            <a href="#about">About</a>
            <ul class="level-2 list-reset" data-test="true" aria-hidden="true">
                <li><a href="#news" tabindex="-1">News</a></li>
                <li><a href="#governance" tabindex="-1">Governance</a></li>
                <li><a href="#diversity" tabindex="-1">Diversity</a></li>
                <li><a href="#contact" tabindex="-1">ContactUs</a></li>
            </ul>
        </li>

        <li aria-haspopup="true">
            <a href="#academics">Academics</a>
            <ul class="level-2 list-reset" data-test="true" aria-hidden="true" class="list-reset">
                <li><a href="#programs" tabindex="-1">Degree Programs</a></li>
                <li><a href="#faculty" tabindex="-1">Faculty</a></li>
                <li><a href="#distance" tabindex="-1">Distance Learning</a></li>
                <li><a href="#libs" tabindex="-1">Libraries</a></li>
            </ul>
        </li>

        <li aria-haspopup="true">
            <a href="#admissions">Admissions</a>
            <ul class="level-2 list-reset" data-test="true" aria-hidden="true" class="list-reset">
                <li><a href="#undergraduate" tabindex="-1">Undergraduate</a></li>
                <li><a href="#tuition" tabindex="-1">Tuition</a></li>
                <li><a href="#financial-aid" tabindex="-1">Financial Aid</a></li>
            </ul>
        </li>

        <li aria-haspopup="true">
            <a href="#visitors">Visitors</a>
            <ul class="level-2 list-reset" data-test="true" aria-hidden="true" class="list-reset">
                <li><a href="#events" tabindex="-1">Events</a></li>
                <li><a href="#campus-map" tabindex="-1">Campus Map</a></li>
                <li><a href="#parking" tabindex="-1">Parking</a></li>
            </ul>
        </li>
    </ul>
</nav>
```

```
$(document).ready(function() {
    // Setup the a11y nav
    $(".nav").setup_navigation();

    // RWD Nav Pattern
    $("body").addClass("js");
    var $menu = $("#menu"),
        $menulink = $(".menu-link"),
        $menuTrigger = $(".has-subnav > a");

    $menulink.click(function(e) {
        e.preventDefault();
        $menulink.toggleClass("active");
        $menu.toggleClass("active");
    });

    $menuTrigger.click(function(e) {
        e.preventDefault();
        var $this = $(this);
        $this
            .toggleClass("active")
            .next("ul")
            .toggleClass("active");
    });
});

$.fn.setup_navigation = function(settings) {
    settings = jQuery.extend(
        {
            menuHoverClass: "show-menu"
        },
        settings
    );

    var top_level_links = $(this).find("> li > a");

    // Set tabIndex to -1 so that top_level_links can't receive focus until menu is open
    $(top_level_links)
        .next("ul")
        .attr("data-test", "true")
        .attr({ "aria-hidden": "true" })
        .find("a")
        .attr("tabIndex", -1);

    // Adding aria-haspopup for appropriate items
    $(top_level_links).each(function() {
        if ($(this).next("ul").length > 0)
            $(this)
                .parent("li")
                .attr("aria-haspopup", "true");
    });

    $(top_level_links).hover(function() {
        $(this)
            .closest("ul")
            .attr("aria-hidden", "false")
            .find("." + settings.menuHoverClass)
            .attr("aria-hidden", "true")
            .removeClass(settings.menuHoverClass)
            .find("a")
            .attr("tabIndex", -1);
        $(this)
            .next("ul")
            .attr("aria-hidden", "false")
            .addClass(settings.menuHoverClass)
            .find("a")
            .attr("tabIndex", 0);
    });

    $(top_level_links).focus(function() {
        $(this)
            .closest("ul")
            .find("." + settings.menuHoverClass)
            .attr("aria-hidden", "true")
            .removeClass(settings.menuHoverClass)
            .find("a")
            .attr("tabIndex", -1);

        $(this)
            .next("ul")
            .attr("aria-hidden", "false")
            .addClass(settings.menuHoverClass)
            .find("a")
            .attr("tabIndex", 0);
    });

    // Hide menu if click or focus occurs outside of navigation
    $(this)
        .find("a")
        .last()
        .keydown(function(e) {
            if (e.keyCode == 9) {
                // If the user tabs out of the navigation hide all menus
                $("." + settings.menuHoverClass)
                    .attr("aria-hidden", "true")
                    .removeClass(settings.menuHoverClass)
                    .find("a")
                    .attr("tabIndex", -1);
            }
        });

    $(document).click(function() {
        $("." + settings.menuHoverClass)
            .attr("aria-hidden", "true")
            .removeClass(settings.menuHoverClass)
            .find("a")
            .attr("tabIndex", -1);
    });

    $(this).click(function(e) {
        e.stopPropagation();
    });
};
```