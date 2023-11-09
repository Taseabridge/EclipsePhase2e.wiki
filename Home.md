# Welcome to the EclipsePhase2e wiki!

## General Design Considerations

The Foundry VTT design is based on the Document class that is managed by the software for synchronization and persistence. If used as expected foundry should also take care of migration for those to an extend. Therfore it seem helpful to always look mostly at how to map rules and processes to the Document kinds, as in the end that is the only place the data can go.

The new way to model that mapping of the game system to the Foundry Document structure is done via declaring and defining classes that extend `foundry.abstract.DataModel`. The messaging how to use that system exactly is incomplete and somewhat defensively unclear if not contradictory. Technically it seems to be capable to do more, but the advice seems to be to do pretty much everything with `Actor` and `Item`, and not trying to add more elegant data structures, especially not adding any `EmbeddedCollection`. Following that advice the central piece of player character representation and actions, `Actor` will be used quite simplistically, and all the stuff added will go into one of the two `EmbeddedCollection` on it, `.items` (containing `Item`). The Other is `effects` containing `ActiveEffect`, which will be extensively used, but as `ActiveEffect` is not a standalone entity in Foundry, which also means they can neither be in `SideBar`, nor `Compendium`, all the rules will have to be instances of `Item`, and `ActiveEffect` will have to live on those instances of `Item`.

The place to expend (and cache) the rules representations for runtime from those intances of `Item` is the preparation of data on the `Document`, especially `Actor`, centrally `Actor.prepareDerivedData()`. Foundry calls the functions to prepare data after every `Document.update()`, which includes creation of a new instance. For details (which functions to overwrite and what the sequence of calls will be) note `Actor extends ClientDocumentMixin(foundry.documents.BaseActor)`, see `prepareData()`.


## Primary Document Types

### Actor
* BaseActor
* Actor

### Item
* BaseItem
* Item

## Links
* [Guidlines](Guidelines)