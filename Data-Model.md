# Data store format
With the move to Vuejs3 and Nuxt3, we are also moving our entire back end data store from traditional RDBMS (mysql) to a graph based data store (neo4j). These pages will break down the data model for UEE.life.

## Graph DB
As seen in the object model at the bottom of this page, instead of records like a traditional DB, the data store for UEE.life is made up of entities and relationships. Everything is interconnected, and to query specific data we navigate between entities through relationships to find the data we need.

## Object Models
### High level object model

![UEE life Graph](https://github.com/uee-life/uee.life.next/assets/22139968/f7344585-4ad2-4acb-8926-c6478dc964d3)

### Locations Example

![UEE life star systems example](https://github.com/uee-life/uee.life.next/assets/22139968/3acd3612-1a0d-4443-ad8b-99991ccf9a23)
