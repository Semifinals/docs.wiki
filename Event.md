# Events Reference

Events are the way Semifinals represents a logical set of matches. They can take many forms, such as tournament brackets, individual sets, and others.

## Types

### Event Object

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| id | string | Unique event ID |
| partitionKey | string | Identical to `id` |
| name | string | Name of the event as given by the author |
| type | [event type](#event-type) | The type of event |

### Event Type

| NAME | VALUE | DESCRIPTION |
| --- | --- | --- |
| SHOWMATCH | 0 | Single series of games played between two teams |
| PICK_UP_GAME | 1 | Contains many [pick-up games](https://en.wikipedia.org/wiki/Pick-up_game) over a long period of time |
| SINGLE_ELIMINATION | 2 | [Single elminiation bracket](https://en.wikipedia.org/wiki/Single-elimination_tournament) |
| DOUBLE_ELIMINATION | 3 | [Double elimination bracket](https://en.wikipedia.org/wiki/Double-elimination_tournament) |

## Endpoints

### Create Event

```http
POST /events
```

Create a new event. Returns an [event object](#event-object) on success.

**JSON Body Params**

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| name | string | What the event will be called |
| type | [event type](#event-type) | The type of event |

### Get Event

```http
GET /events/{event.id}
```

Returns the [event object](#event-object) of the given event.

### Modify Event

```http
PATCH /events/{event.id}
```

Modifies the given event. Returns the new [event object](#event-object) on success.

**JSON Body Params**

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| name | string? | What the event will be called |

### Delete Event

```http
DELETE /events/{event.id}
```

Deletes the given event. Returns a `204 No Content` response on success.