Usually, a filter is applied to a few actions. With the MVC3 extension for Ninject this is done by adding a condition to the filter binding. The available overloads of `When` are a bit different than for other Ninject bindings. Below you find examples of the available `When` overloads.

<pre class="syntax brush-csharp">
```text
// LogFilter is applied to controllers that have the LogAttribute
this.BindFilter&lt;LogFilter>(FilterScope.Controller, 0)
     .WhenControllerHas&lt;LogAttribute>()
     .WithConstructorArgument("logLevel", Level.Info);
 
// LogFilter is applied to actions that have the LogAttribute
this.BindFilter&lt;LogFilter>(FilterScope.Action, 0)
     .WhenActionHas&lt;LogAttribute>()
     .WithConstructorArgument("logLevel", Level.Info);
 
// LogFilter is applied to all actions of the HomeController
this.BindFilter&lt;LogFilter>(FilterScope.Action, 0)
     .WhenControllerTypeIs&lt;HomeController>()
     .WithConstructorArgument("logLevel", Level.Info);
 
// LogFilter is applied to all Index actions
this.BindFilter(FilterScope.Action, 0)
     .When((controllerContext,  actionDescriptor) =>
                actionDescriptor.ActionName == "Index")
     .WithConstructorArgument("logLevel", Level.Info);
```
</pre>

Further Information on this topic:

* [[Dependency Injection for filters]]
* [[Filter Configurations]]