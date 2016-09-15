# The View Model Programming Guide

*This document describes the components of a View Model in Adventurer's Codex, and the various responsibilities, and techniques involved in developing them.*

## Overview

The View Model is a function-object that manages the data and display functionality of a particular part of Adventurer's Codex. These View Models are the basis for how Adventurer's Codex displays, tracks, updates, and records information entered by the user, and each View Model is responsible for handling events that relate to it's information.


### Example

An example of a View Model in Adventurer's Codex is taken from the Notes View Model below:

```js
function NotesViewModel() {
    var self = this;

    self.note = ko.observable(new Note());

    self.init = function() {
        Notifications.global.save.add(function() {
            self.note().save();
        });
    };

    self.load = function() {
        var key = CharacterManager.activeCharacter().key();
        var note = Note.findBy(key);
        if (note.length > 0) {
            self.note(note[0]);
        } else {
            self.note(new Note());
        }
        self.note().characterId(key);

        //Subscriptions
        self.note().text.subscribe(self.note.save);
    };

    self.unload = function() {
        self.note().save();
    };
}
```

This View Model has 3 distinct parts:

- An Initialization Step
- A Data Loading Step
- A Data Unloading Step

For More information on what each of these steps is supposed to do, please see *The View Model Life Cycle*.

A View Model, like the one above is bound to a particular section in the corresponding HTML view. A section of the Notes View HTML is presented below:

```HTML
<div class="panel panel-default bio">
  <div class="panel-body">
	<!-- Notes -->
	<div class="panel-body" data-bind="with: note">
		<div class="form-horizontal">
			<div class="form-group">
				<div class="">
					<textarea class="form-control dark-area" rows="20" id="text"
						placeholder="Captain's Log..." data-bind="textInput: text"></textarea>
				</div>
			</div>
		</div>
	</div>
  </div>
</div>
```

The various attributes in the view model are bound to attributes in the view in a typical Knockout.js fashion.

At the highest level, a view model is tasked with displaying data from the database to a user, responding to internal data changes, recording a user's changes, and persisting them back to the database.


## The View Model Life Cycle

A view model can respond to many different events throughout the application, but there are 3 required events that every view model must provide endpoints for.

- The Initialization Step
- The Data Loading Step
- The Data Unloading Step

Each of these steps has a distinct purpose and set of actions that a view model should take.

### Initialization

When the application is first initialized, each ViewModel is given a chance to set up any first time operations or state via a call to it's `init` method.

```js
function NotesViewModel() {
    var self = this;

    self.init = function() {
        // Do work here.
    };
};
```

During this step, view models should set up any internal state that it requires, or set up subscriptions to Application-wide Event Notifications.

**Note** This method will only be called once per application load, when the app has finished starting up the base services, but before any data has been loaded in. During this step a character has not been loaded or set as active, and `init` should make no effort to set up character-dependant data.


### Data Loading

After the application has been initialized, but before the app is ready to display information to the user for them to begin using the app, the `load` method is invoked on each relevant View Model.

Unlike the `init` call, `load` is called whenever a new character's data is to be loaded in. At this point the `CharacterManager` has chosen an active character to be loaded, and View Models should use this call to fetch and compute any character-dependent data that they need. This is also a point for the view models to subscribe to internal KO observables and set up App-wide Notifications.


```js
function NotesViewModel() {
    var self = this;

    self.init = function() {
        // Do initial work here.
    };

    self.load = function() {
        // Do data load work here.
    };
};
```

**Note** Since this method is called multiple times, a View Model should be sure to unsubscribe to all Notifications it has chosen to subscribe to when a character is unloaded. Failing to unsubscribe to events which were subscribed to in `load` will cause duplicate subscriptions. This issue is avoided by moving all possible Notification subscriptions to `init` instead.


### Data Unloading

Once a user decides to unload a character's data, either by closing the page, or by switching characters, the `unload` method is invoked on the view models. View Models should use this call to unload, and persist any data that depends on the current character. It is recommended to persist any data that may not have been saved already, and to clear all fields in the view model to ensure that remnants are not left for the next character.

At this point in the transition, the CharacterManager still holds the value of the current active character (before the switch).

```js
function NotesViewModel() {
    var self = this;

    self.init = function() {
        // Do initial work here.
    };

    self.load = function() {
        // Do data load work here.
    };

    self.unload = function() {
        // Do data unload work here.
    };
};
```

As mentioned above, this is the time to unsubscribe from all notifications or events subscribed to in the `load` call before they will be duplicated when a new character is loaded in.


## Common Application-Wide Events

Although there are many different types of events in the Application LifeCycle that a View Model can be notified of, the most important events are listed here. While is is not mandatory that a View Model use these events, it is recommended.


### Notification: global.save

`Notifications.global.save`

This notification is dispatched when the user has triggered an operation that requires the View Models to persist their data apart from loading/unloading a character or closing the page.


## Handling Updates From Other Places

View Models often have to be notified of data else where in the application changing, and react to said changes. One example is if a View Model needs to calculate a precomputed value, like a Skill Modifier.

We know that a skill's modifier is calculated like so:

```
Modifier = Proficiency Bonus + Ability Score Modifier
```

In order to ensure that the values for a given skill's modifier is up to date, even if the player changes their Proficiency Bonus or Ability Score Modifier, the View Model needs to subscribe to events from the Ability Scores and Other Stats View Models.

### Example

In the example code below, we can see that after the skills are loaded in, the Skills View Model sets up subscriptions to 2 different events: `AbilityScores.changed`, and `Stats.changed`. When either set of data is updated, the `dataHasChanged` method is invoked and the Skills View Model tells each of it's skills to reload their data from the database and recalculate any modifiers.

This approach ensures that users always see the most updated versions of their skills whenever they update any part of the application.

```js
function SkillsViewModel() {
    var self = this;

    self.skills = ko.observableArray([]);

    // ...

    self.load = function() {
        var skills = Skill.findAllBy(CharacterManager.activeCharacter().key());

        if (skills.length === 0) {
            self.skills(self._defaultSkills());
            self.skills().forEach(function(e, i, _) {
                e.save();
            });
        } else {
            self.skills(skills);
        }

        //Subscriptions
        Notifications.abilityScores.changed.add(self.dataHasChanged);
        Notifications.stats.changed.add(self.dataHasChanged);
        // ...
    };

    self.unload = function() {
        self.skills().forEach(function(e, i, _) {
            e.save();
        });
        self.skills([]);
        Notifications.abilityScores.changed.remove(self.dataHasChanged);
        Notifications.stats.changed.remove(self.dataHasChanged);
    };

    // ...

    self.dataHasChanged = function() {
        self.skills().forEach(function(e, i, _) {
            e.updateValues();
        });
    };
}
```

**Remember** As in the above code, the `unload` call unsubscribes from any Notifications it previously subscribed to in the `load` call.


## Utilities

View Models, especially Tab View Models are little more than containers for other View Models, and they have a very simple job: to pass on events to their children. Since this is the case, a set of View Model Utility functions have been created under the `utilities` directory in the application. If you need to pass along events to child view models you can use these utilities to save you some time.

### Example

Here's an example taken from the Equipment Tab View Model. As you can see, this view model only passes on init, load, unload, and clear events to it's children.

```js
'use strict';

function EquipmentTabViewModel() {
    var self = this;

    self.weaponsViewModel = ko.observable(new WeaponsViewModel());
    self.armorViewModel = ko.observable(new ArmorViewModel());

    self.init = function() {
        ViewModelUtilities.initSubViewModels(self);
    };

    self.load = function() {
        ViewModelUtilities.loadSubViewModels(self);
    };

    self.unload = function() {
        ViewModelUtilities.unloadSubViewModels(self);
    };

    self.clear = function() {
        ViewModelUtilities.clearSubViewModels(self);
    };
}
```

**Note:** Only View Models that are both children of the current view model, *and* who's member name contain the ending 'ViewModel' will be acted on by the utility functions.
