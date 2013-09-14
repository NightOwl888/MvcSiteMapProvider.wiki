MvcSiteMapProvider supports adding user-defined data to the nodes. This is useful if you need to make customizations that require extra values to be configured for an individual node.

### Default Behavior

By default, when you add a custom attribute, it is automatically added to both the Attributes and RouteValues dictionaries of the node. This is because for MVC the primary usage of a custom attribute is to add a custom route value. When values are added to RouteValues, they also automatically show up in the URL that is generated.

For example, if you were to add "id" and "type" attributes to your node, the result would be that you would have "id" and "type" attributes in both the Attributes and RouteValues properties of the ISiteMapNode instance.

```xml
<mvcSiteMapNode title="Home" controller="Home" action="Index">
    <mvcSiteMapNode title="Flashlight with Remote Control" controller="Product" action="Details" id="45" type="camping-supplies"/>
</mvcSiteMapNode>
```

The "Flashlight with Remote Control" node would therefore have a URL that is resolved with both "id" and "type" parameters in it. Exactly how the URL gets resolved is controlled by your ASP.NET route configuration. You can change the ASP.NET route to get a different result.

If you use the above example with the default MVC route, you will get a URL generated as "/Product/Details/45?type=camping-supplies".

### Ignoring RouteValues

You can specify to exclude adding the attribute to the RouteValues dictionary so it doesn't affect the generated URL. This allows you to specify attributes that can be used for other purposes, such as providing additional data for use in the HTML helper template.

To exclude the attribute "type" in our example above example, you can add the name of the attribute to the "MvcSiteMapProvider_AttributesToIgnore" appSettings value in the web.config file.

```xml
<appSettings>
    <add key="MvcSiteMapProvider_AttributesToIgnore" value="type" />
</appSettings>
```

If using an external DI container, this setting can be found on the constructor of the SiteMapXmlReservedAttributeNameProvider in a parameter named "attributesToIgnore", which is type IEnumerable<string>.

Now when the URL is generated, it will no longer include the "type" attribute: "/Product/Details/45".

### Making Use of a Custom Attribute

Whether or not the "type" parameter is added to the "AttributesToIgnore" setting, it is made available in the Attributes property of the node for use in your views and controller actions. 