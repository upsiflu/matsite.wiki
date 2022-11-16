# Backend and Sync

## Database

see [Firebase Console](https://console.firebase.google.com/u/0/project/matsite-1245a/firestore)

## Sync

Preset articles are not synced. Custom articles are stored in plain Html, indexed by unique id. Every edit is immediately synced. The last overwrite 'wins'.

### (1) Body sync

```
Segment.view =
   ...
   Html.node "sync-hypertext"
```

See [`sync-hypertext` in append-log.js](https://github.com/upsiflu/matsite/blob/54e21de19c6f8098fd01e968da646db94035ea68/append-log.js#L224)

### (2) Article sync

```elm
type alias Article =
    { id : String
    , caption : { text : String, showsDate : Bool }
    , info : Maybe InfoChoice
    , body : BodyChoice
    , shape : Shape
    , fab : Maybe Fab
    , additionalClasses : List String
    }
```

This record can be edited with controls. Each individual edit generates an `Action`:

```elm
type Article.Action
    = WithCaption { text : String, showsDate : Bool }
    | WithInfo (Maybe InfoChoice)
    | WithBody BodyChoice
    | WithShape Shape
    | WithFab (Maybe Fab)
    | WithClasses (List String)
```

These Actions are encoded and stored in a history list. With `Undo` and `Redo`, you can reorder it.

The History is accumulated at the level of the `Accordion.elm` and interwoven with its Actions:

```elm
type Accordion.Action
    = Name String
    | Modify Article.Action
    | Go Direction
    | Insert Direction
    | Delete
    | Reset String
    | Undo IntentId
```

On loading the page, all actions are replayed to recreate the initial state before rendering the Accordion.

## Conceptual flow

Articles and the Accordion are orthogonal to each other. One can imagine to load a different set of Articles or a different data-type than the Accordion loading Articles. They are connected by unique ids.

## Problem: id impermanence.

Perhaps a functionality `rename` would be useful: renaming an article hypertext HTML.
Need Workflow design.


