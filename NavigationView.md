# NavigationView
Represents a container that enables navigation of app content. It has a header, a view for the main content, and a menu pane for navigation commands.

![NavigationView Preview](https://github.com/MarquitosPT/Marquitos.Blazor/wiki/assets/NavigationView.PNG)

Example:
```html
<NavigationView IsBackButtonVisible="true">
    <MenuItems>
        <NavMenu/>
    </MenuItems>

    <Frame>
        <div class="content px-4">
            @Body
        </div>
    </Frame>
</NavigationView>
```