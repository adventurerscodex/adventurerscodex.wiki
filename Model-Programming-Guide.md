*This document describes the expected behavior, conventions, and functionality in a typical model class in Adventurer's Codex.*

# Overview

A Model class, as specified by the MVC paradigm is a container for the given data-model state and values stored by an application. In practice these classes also incorporate helper functionality, convenience values based on their properties, and the ability to perform CRUD operations to persist their state to a database.

## Example

```js
function Note() {
  var self = this;

  // This PersistenceService token can be used later to easily save/update/delete this object.
  self.ps = PersistenceService.register(Note, self);

  // This mapping determines what properties will be persisted to the database.
  self.mapping = {
    include: ['characterId', 'text', 'dateCreated']
  };

  /* Stored Properties */

  self.characterId = ko.observable();
  self.text = ko.observable();
  self.dateCreated = ko.observable(new Date());

  /* Helper Methods */

  self.humanReadableDate = function() {
    // Let's pretend that Javascript has built-in formatting.
    return self.dateCreated().rfc822();  
  };

  /* Database Convenience Methods */

  self.importValues = function(values) {
    var mapping = ko.mapping.autoignore(self, self.mapping);
    ko.mapping.fromJS(values, mapping, self);
  };

  self.exportValues = function() {
    var mapping = ko.mapping.autoignore(self, self.mapping);
    return ko.mapping.toJS(self, mapping);
  };

  self.save = function() {
    self.ps.save();
  };

  self.delete = function() {
    self.ps.delete();
  };
}
```

A model typically has 3 parts:

1. Stored Properties: Which contain the actual data that is contained in a model.
2. Database Mappings and Import/Export Methods: Which allow the PersistenceService to persist their stored properties.
3. Helper Methods: Which provide additional functionality or transformations to the data.

All three of these parts is included in the example above.

# Additional Notes

Below are some additional information regarding models in Adventurer's Codex that might be of note to new developers.

## Mapping and AutoIgnore

Added in v1.1 of Adventurer's Codex is a plugin to Knockout's built-in mapping that allows for developers to specify what properties should be included in the database. All other fields are not persisted. This was an improvement over the previous method which forced developers to specify the inclusion/exclusion of every field.

**Use of this method/plugin is strongly recommended.**

### Example

To use this plugin, call the global `ko.mapping.autoignore` function as follows:

```js
var mapping = ko.mapping.autoignore(myObject, {
    include: ['characterId', 'text', 'dateCreated']
});

```

Below is a typical example model that implements this plugin inside it's `importValues` and `exportValues` methods.

*Note*: Unrelated code/properties have been omitted for clarity.

```js
function Note() {
  var self = this;
  self.ps = PersistenceService.register(Note, self);
  self.mapping = {
    include: ['characterId', 'text', 'dateCreated']
  };

  /* Model Properties */

  self.characterId = ko.observable();
  self.text = ko.observable();
  self.dateCreated = ko.observable(new Date());

  //...

  self.importValues = function(values) {
    var mapping = ko.mapping.autoignore(self, self.mapping);
    ko.mapping.fromJS(values, mapping, self);
  };

  self.exportValues = function() {
    var mapping = ko.mapping.autoignore(self, self.mapping);
    return ko.mapping.toJS(self, mapping);
  };

  //...
```
