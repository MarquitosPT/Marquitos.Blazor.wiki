# NavigationView
Represents a container that enables navigation of app content. It has a header, a view for the main content, and a menu pane for navigation commands.

![NavigationView Preview](https://github.com/MarquitosPT/Marquitos.Blazor/wiki/assets/NavigationView.PNG)

Example:
```html
<NavigationView IsBackButtonVisible="true">
    <MenuItems>
        <NavigationViewItem>
            <Icon>…</Icon>
            <Content>Home</Content>
        </NavigationViewItem>
        <NavigationViewItem>
            <Icon>…</Icon>
            <Content>More options</Content>
            <MenuItems>
                <NavigationViewItem>
                    <Icon>…</Icon>
                    <Content>Sub menu example</Content>
                </NavigationViewItem>
            </MenuItems>
        </NavigationViewItem>
    </MenuItems>

    <Frame>
        <div class="content px-4">
            @Body
        </div>
    </Frame>
</NavigationView>
```