# Rewrite after December 2017, this is not accurate after v1.5.3

*This document describes some tips and tricks to use when debugging issues during development of Adventurer's Codex. This document is **not static, and is heavily dependent on the internal workings of the app and it's build process.*

# Overview

There's a lot of moving parts in Adventurer's Codex, and as a developer you'll need to be able to identify when and where issues will arise. This document can function as a guide to help you nail down the problem

Because of the limited optimization during the build and deployment phases of Adventurer's Codex (which is subject to change), we can access the features of Adventurer's Codex directly trough the dev console in your browser.


# Using the Console


## Finding the Active character

The `CharacterManager` is available in the Global Namespace, so you can use it in your console like so:

```js
CharacterManager.activeCharacter()
```

This will give you the character model object that corresponds to the current active character.


## Making Storage Queries

Although you can see the current state of any model object's persisted values by going to the browser's local storage browser, this is usually not helpful. Adventurer's Codex stores **a lot of data** in local storage so finding what you want can be tricky.

![A typical local storage view](https://dl.dropboxusercontent.com/s/cnlnbhcltv6mzmj/Screenshot%202016-09-16%2015.51.10.png?dl=0)

The good news is that you can access the values of any mapped-model object using the Persistence Service. Like all services in Adventurer's Codex, the Persistence Service lives in the Global Namespace.

```js
>>> PersistenceService.findAll(Character)
```

If you need to filter them by character id, you can do the following instead. In this example we use the `CharacterManager` to find the name of the current active character's name.

```js
>>> PersistenceService.findAll(Profile).filter(function(e, i, _){
    return e.characterId() == CharacterManager.activeCharacter().key();
})[0].characterName();
```

You can also use the `PersistenceService` internal `_findAllObjs` which is really helpful in debugging if you want to see the raw database state.

```js
PersistenceService._findAllObjs('Profile')[0]
```

Keep in mind, using this API you will receive a copy of the data in local storage in it's raw entry form.

```js
{
  id: "0",
  data: {
    // actual data here
  }
}
```


## Inspecting View Model State

The root view model is also available as an object in the Global Namespace. This allows you to see the current values of view model state at any time, without setting breakpoints!

```js
// Inspect the value of a KO Computed Observable.
viewModel.statsTabViewModel().heath().hitPoints();
```


## Sending Notifications

The `Notifications` system is also available in the console. For example, if you'd like to test sending Short Rest Notifications, you can do so as follows:

```js
Notifications.events.shortRest.dispatch();
```

You can also send user alerts like so:

```js
Notifications.userNotification.successNotification.dispatch('Woo!');
```

![](https://dl.dropboxusercontent.com/s/v5ptk1enwuwdmnd/Screenshot%202016-09-16%2016.11.43.png?dl=0)

This can be useful when tracking down issues that are caused when certain notifications are received.

### Listening for Notifications

If you'd like to subscribe to Notifications for debugging purposes you can do that too via the console.

```js
Notifications.global.save.add(funciton() {
    console.log('SAVING!!!');
});
```


## Subscribing to Observable Changes

Taking advantage of the fact that the Root View Model is in the namespace, just like with Notifications you can also subscribe to individual properties on live objects:

```js
viewModel.skillsTabViewModel().skillsViewModel().skills.subscribe(function() {
    console.log('WOO! A skill was added or deleted.');
});
```

