*This guide reviews the common pitfalls, and design decisions that need to be made when designing view templates for Adventurer's Codex.*

# Overview

A view, of the context of this article, is any Knockout aware template or raw HTML file that is used in Adventurer's Codex. These are usually, but not always, bound to a single ViewModel.


# Views and Business Logic

When designing views it is important, for portability, and clarity, to abstract business logic away from the views (templates). Technically, Knockout allows for arbitrary Javascript to be executed inside of data-bindings. This should be avoided however as it leads to embedded, and therefore untestable code. Instead it is recommended to wrap all logic, or as much as possible, into a method on the ViewModel and use the value of that method as the binding. See the examples below.

**Bad**

```html
<div data-bind="value: String(spellLevel() / 100) + %"></div>
```

**Good**

```html
<div data-bind="value: spellPercentLabel"></div>
```

```js
function MyViewModel() {
   self.spellPercentLabel = ko.computed(function() {
     return String(self.spellLevel() / 100) + %
   });
}
```