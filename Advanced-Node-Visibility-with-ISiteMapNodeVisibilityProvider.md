In some situations, nodes should be visible in the breadcrumb trail but not in a complete sitemap. This can be solved using the concept of *ISiteMapNodeVisibilityProvider*, that can be specified globally for every node in the sitemap or granularly on a specific sitemap node.

It is possible to implement your own *ISiteMapNodeVisibilityProvider*, as is done in the sample application. There is also a standard *FilteredSiteMapNodeVisibilityProvider*, which filters sitemap node visibility based on the control that is currently rendering the sitemap node.

## Using FilteredSiteMapNodeVisibilityProvider

In order to make use of *FilteredSiteMapNodeVisibilityProvider*, the following steps should be taken:

1 - If the *FilteredSiteMapNodeVisibilityProvider* should be used globally for all nodes in the sitemap, modify Web.config and set the appSettings MvcSiteMapProvider_DefaultSiteMapNodeVisibiltyProvider attribute to "MvcSiteMapProvider.FilteredSiteMapNodeVisibilityProvider, MvcSiteMapProvider". Here's an example when using the internal DI container:
```xml
<appSettings>
	<add key="MvcSiteMapProvider_DefaultSiteMapNodeVisibiltyProvider" value="MvcSiteMapProvider.FilteredSiteMapNodeVisibilityProvider, MvcSiteMapProvider"/>
</appSettings>
```
If using an external DI container, you need to set the `defaultProviderName` constructor argument of SiteMapNodeVisibilityProviderStrategy in your MvcSiteMapProvider module (the name of the module varies depending on the DI container). This is how that would look with Ninject:

```csharp
this.Kernel.Bind<ISiteMapNodeVisibilityProviderStrategy>().To<SiteMapNodeVisibilityProviderStrategy>()
    .WithConstructorArgument("defaultProviderName", "MvcSiteMapProvider.FilteredSiteMapNodeVisibilityProvider, MvcSiteMapProvider");
```
<br>
2 - For every node, specify the visibility attribute. Here's an example in XML:
```xml
<mvcSiteMapNode title="Administration" area="Admin" clickable="false" visibility="SiteMapPathHelper,!*" />
```
<br>
The visibility attribute can contain a comma-separated list of controls in which the sitemap node should be rendered or not. These are processed left-to-right and can be inverted using an exclamation mark. Here's a break down of the above example:<br>

| **Directive** | **Meaning** |
| ------------- | ----------- |
| SiteMapPathHelper | The node is visible in the SiteMapPathHelper. |
| !* | The node is invisible in any other control. |

Note that an implicit * (The node is visible in any control) is added at the end of the list.

Here is a list of the types that can be specified in the FilteredSiteMapNodeVisibilityProvider.

| Type | What it Affects |
| ---- | --------------- |
| CanonicalHelper | The Canonical HTML Helper |
| MenuHelper | The Menu HTML Helper |
| MetaRobotsHelper | The Meta Robots HTML Helper |
| SiteMapHelper | The SiteMap HTML Helper |
| SiteMapPathHelper | The SiteMapPath HTML Helper |
| SiteMapTitleHelper | The Title HTML Helper |
| XmlSiteMapResult | The sitemaps XML output of the /sitemap.xml endpoint |

## Creating a Custom SiteMapNodeVisibilityProvider
In order to create a custom SiteMapNodeVisibilityProvider, to following steps should be taken:

1 - Create a new class implementing SiteMapNodeVisibilityProviderBase

```csharp
using System.Collections.Generic;
using System.Web;
using MvcSiteMapProvider;

namespace MyCompany
{
    public class MyCustomVisibilityProvider : SiteMapNodeVisibilityProviderBase
    {
        public bool IsVisible(ISiteMapNode node, IDictionary<string, object> sourceMetadata)
        {
            // Convert to MvcSiteMapNode
            var mvcNode = node as MvcSiteMapNode;
            if (mvcNode == null)
            {
                return true;
            }

            // Is a visibility attribute specified?
            string visibility = mvcNode["visibility"];
            if (string.IsNullOrEmpty(visibility))
            {
                return true;
            }
            visibility = visibility.Trim();
            
            //process visibility
            switch (visibility)
            {
                case "Condition1":
                    //...
                    return false;

                case "Condition2":
                    //...
                    return false;
            }

            return true;
        }
    }
}
```

2 - Modify Web.config and set the MvcSiteMapProvider_DefaultSiteMapNodeVisibiltyProvider (internal DI container only) to contain your Visibility Provider namespace and assembly like so:
```xml
<appSettings>
	<add key="MvcSiteMapProvider_DefaultSiteMapNodeVisibiltyProvider" value="MyCompany.MyCustomVisibilityProvider, MyWebProject"/>
</appSettings>
```

*MyWebProject should be the name of the dll that is created by your MVC project*

3 - For every node, specify the visibility attribute. Here's an example in XML:
```xml
<mvcSiteMapNode title="Administration" area="Admin" visibility="Condition1" />
<mvcSiteMapNode title="Settings" area="Admin" visibility="Condition2" />
```

