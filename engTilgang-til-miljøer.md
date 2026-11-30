> For Norwegian, see [[Tilgang til miljøer]]

# Access to environments
> _This page belongs to [[How to use Grep's SPARQL service|engHvordan-bruke-Greps-SPARQL-tjeneste]]_

Here is an overview of the endpoints of the different environments for Grep's SPARQL service:

1. **Beta:**<br>
The Beta environment is the preferred test environment. Use it if, for instance, you want to test larger queries.
Data is imported from REST in production every evening, currently at around 23:30.
     1. Workbench: https://sparql-beta-data.udir.no/#/dataset/repositories/query
     1. API: [[https://sparql-beta-data.udir.no/repositories/[name of repository]|https://sparql-beta-data.udir.no/repositories/201906]]

1. **Production (Prod):**<br>
The production environment gets data from REST in Prod every night, currently at around 00:30.
     1. Workbench: https://sparql-data.udir.no/#/dataset/repositories/query
     1. API: [[https://sparql-data.udir.no/repositories/[name of repository]|https://sparql-data.udir.no/repositories/201906]]

## The Grep sandbox (external and experimental)
The Grep sandbox is **not** one of Udir's environments. It is an open, experimental SPARQL endpoint with a copy of the Grep data, developed by Are Mjølsnes (who works with Grep day to day, but the environment is nevertheless placed outside Udir). It may change, be down or disappear without notice, and must not be used in production. It may still be useful to look at, for example to try out an ontology and links to other knowledge graphs. Read more about what you will find there in [[Experimenting with an ontology for Grep|engOntologi-for-Grep]].

- Workbench: https://sparql.mjolne.com (choose the endpoint "Sandkassen")
- API: https://grep-fuseki-v3.fly.dev/ds/query
- Documentation: https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen
