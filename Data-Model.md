# Data store format
With the move to Vuejs3 and Nuxt3, we are also moving our entire back end data store from traditional RDBMS (mysql) to a graph based data store (neo4j). These pages will break down the data model for UEE.life.

## Graph DB
As seen in the object model at the bottom of this page, instead of records like a traditional DB, the data store for UEE.life is made up of entities and relationships. Everything is interconnected, and to query specific data we navigate between entities through relationships to find the data we need.

## Entities
### Locations
System object:
```JSON
{
   "rsi_id": "12345",
   "code": "STANTON",
   "type": ["SINGLE_STAR", "BINARY"],
   "name": "Stanton",
   "description": "Descriptive text",
   "size": 0-10,
   "population": 0-10,
   "economy": 0-10,
   "danger": 0-10,
   "image_url": "some/image/path"
}
```
OrbitalBody object:
```JSON
{
   "rsi_id": "12345",
   "code": "STANTON.PLANETS.DAYMAR",
   "designation": "Stanton 2b"
   "type": ["PLANET", "MOON"],
   "name": "Daymar",
   "description": "Descriptive text",
   "habitable": [true, false],
   "fairchance": [true, false],
   "population": 0-10,
   "economy": 0-10,
   "danger": 0-10,
   "image_url": "some/image/path"
}
```

Location object:
```JSON
{
   "rsi_id": "12345",
   "code": "STANTON.LZS.ORISON",
   "designation": "Orison"
   "type": ["LZ", "???"],
   "name": "Orison",
   "description": "Descriptive text",
   "habitable": [true, false],
   "population": 0-10,
   "economy": 0-10,
   "danger": 0-10,
   "image_url": "some/image/path"
}
```

### User entities
Citizen
```JSON
{
   "handle": "Capn_Flint",
   "name": "Flint McBane",
   "verified": true
}
```

## Entity Graphs
### High level object model

![UEE life Graph](https://github.com/uee-life/uee.life.next/assets/22139968/a5ddf1c4-b529-45e7-a1c8-aa09f3107623)

### Locations Example

![UEE life star systems example](https://github.com/uee-life/uee.life.next/assets/22139968/3acd3612-1a0d-4443-ad8b-99991ccf9a23)
