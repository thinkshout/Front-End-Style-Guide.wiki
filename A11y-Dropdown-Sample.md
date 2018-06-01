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