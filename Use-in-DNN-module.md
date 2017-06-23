*DRAFT*

## Configuration

```C#
// ReactConfig.cs

using R7.Dnn.Extensions.React;
using WebActivatorEx;

[assembly: WebActivatorEx.PreApplicationStartMethod (typeof (YourModule.React.ReactConfig), "Configure")]

namespace YourModule.React
{
    public static class ReactConfig
    {
        public static void Configure ()
        {
            DnnReact.ConfigureOnce ();

            DnnReact.AddScriptWithoutTransform ("~/DesktopModules/MVC/YourModule/js/lib/bundle.js");

            DnnReact.AddScriptsWithoutTransform (
                "~/DesktopModules/MVC/YourModule/js/lib/Component1.js",
                "~/DesktopModules/MVC/YourModule/js/lib/Component2.js"
            );
        }
    }
}
```

## Simple usage in MVC

```C#
@inherits DotNetNuke.Web.Mvc.Framework.DnnWebViewPage<MiniGalleryViewModel>

@using System.Collections.Generic
@using DotNetNuke.Web.Mvc.Helpers
@using DotNetNuke.Web.Client.ClientResourceManagement
@using DotNetNuke.Framework
@using DotNetNuke.Framework.JavaScriptLibraries
@using DotNetNuke.Common
@using DotNetNuke.Common.Utilities
@using R7.Dnn.Extensions.React

@{
    JavaScript.RequestRegistration ("React");
    JavaScript.RequestRegistration ("ReactDOM");
    ClientResourceManager.RegisterScript (Dnn.DnnPage, "~/DesktopModules/MVC/YourModule/js/lib/Hello.js");
}

@Dnn.ReactWithInit("Hello", new {
    name = "John Doe"
})
```

## Simple usage in WebForms

```C#
<%@ Register TagPrefix="dnn" TagName="JavaScriptLibraryInclude" Src="~/admin/Skins/JavaScriptLibraryInclude.ascx" %>
<%@ Register TagPrefix="dnn" Namespace="DotNetNuke.Web.Client.ClientResourceManagement" Assembly="DotNetNuke.Web.Client" %>
<%@ Import Namespace="R7.Dnn.Extensions.React" %>

<dnn:JavaScriptLibraryInclude runat="server" Name="React" />
<dnn:JavaScriptLibraryInclude runat="server" Name="ReactDOM" />
<dnn:DnnJsInclude runat="server" FilePath="~/DesktopModules/MVC/YourModule/js/lib/Hello.js" />

<%= ReactRenderer.ReactWithInit ("Hello", new { name = "John Doe" }) %>
```

