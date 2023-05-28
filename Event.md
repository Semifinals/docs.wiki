Events are the way Semifinals represents a logical set of matches. They can take many forms, such as tournament brackets, individual sets, and others.

## Objects

### Event Object

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| id | string | Unique event ID |
| partitionKey | string | Identical to `id` |
| name | string | Name of the event as given by the author |
| type | [event type](#event-type) | The type of event |

### Event Team

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| id | string | Unique team ID |
| name | string | The name of the team |
| icon | string | Icon hash used to fetch the icon from the CDN |

### Set Object

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| id | string | Unique set ID |
| partitionKey | string | ID of the parent event |
| name | string? | Name of the set |
| status | [set status](#set-status) | The current status of the set |
| teams | array of [event teams](#event-team) | The teams participating in the set |
| score | [set score](#set-score) | The current score for teams in the set |
| scheduledStartAt | integer? | The unix timestamp for the scheduled set start time |
| _ts | integer | The unix timestamp for when the set was created |
| prepareStartedAt | integer? | The unix timestamp for when the set preparation started |
| startedAt | integer? | The unix timestamp for when the set was started |
| confirmStartedAt | integer? | The unix timestamp for when the set confirmation started |
| finishedAt | integer? | The unix timestamp for when the set was finished |

### Set Score

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| [team.id] | double | The current score of the team, where the key is the team's ID |

## Enums

### Event Type

| NAME | VALUE | DESCRIPTION |
| --- | --- | --- |
| SHOWMATCH | 0 | Single series of games played between two teams |
| PICK_UP_GAME | 1 | Contains many [pick-up games](https://en.wikipedia.org/wiki/Pick-up_game) over a long period of time |
| SINGLE_ELIMINATION | 2 | [Single elimination bracket](https://en.wikipedia.org/wiki/Single-elimination_tournament) |
| DOUBLE_ELIMINATION | 3 | [Double elimination bracket](https://en.wikipedia.org/wiki/Double-elimination_tournament) |

### Set Status

| NAME | VALUE | DESCRIPTION |
| --- | --- | --- |
| NOT_STARTED | 0 | The set has not started yet |
| PREPARING * | 1 | The set is ready to start and waiting on players readying up |
| IN_PROGRESS | 2 | The set is currently in progress |
| CONFIRMING * | 3 | The set is completed and awaiting confirmation of score report | 
| FINISHED | 4 | The set is finished |

\* Only occur in sets which can be controlled by the players.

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

### Add Team to Event

```http
PUT /events/{event.id}/teams/{team.id}
```

Adds a team to the given event. This acts as registration for the event. Returns with the [event team](#event-team) on success.

### Get Teams in Event

```http
GET /events/{event.id}/teams
```

Get the teams participating in the given event. Returns an array of all [event teams](#event-team) in the event on success.

### Remove Team from Event

```http
DELETE /events/{event.id}/teams/{team.id}
```

Removes a team from the given event. Returns a `204 No Content` response on success.

### Create Set

```http
POST /events/{event.id}/sets
```

Creates a new set. Returns a [set object](#set-object) on success.

**JSON Body Params**

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| name | string? | Name to give the set |
| scheduledStartAt * | integer? | Unix timestamp for when the set should start |

\* Cannot be set to a time in the past

### Get Set

```http
GET /events/{event.id}/sets/{set.id}
```

Returns the [set object](#set-object) of the given set.

### Modify Set

```http
PATCH /events/{event.id}/sets/{set.id}
```

Modifies the given set. Returns the new [set object](#set-object) on success.

**JSON Body Params**

| FIELD | TYPE | DESCRIPTION |
| --- | --- | --- |
| name | string? | Name to give the set |
| scheduledStartAt * | integer? | Unix timestamp for when the set should start |

\* Cannot be set to a time in the past

### Delete Set

```http
DELETE /events/{event.id}/sets/{set.id}
```

Deletes the given set. Returns a `204 No Content` response on success.

### Add Team to Set

```http
PUT /events/{event.id}/sets/{event.id}/teams/{team.id}
```

Add a team to the given set. Returns the added [event team](#event-team) on success.

### Get Teams in Set

```http
GET /events/{event.id}/sets/{event.id}/teams
```

Get the teams participating in the given set. Returns an array of all [event teams](#event-team) in the set on success.

### Remove Team from Set

```http
DELETE /events/{event.id}/sets/{event.id}/teams/{team.id}
```

Remove a team from the given set. Returns a `204 No Content` response on success.