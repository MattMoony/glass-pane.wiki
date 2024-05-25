> [!NOTE]
> The backend was composed with [Express](https://expressjs.com/) as its web framework. Everything's written in TypeScript.

# Database

I've decided to use an SQL database for everything (at least for now), even though noSQL options like Neo4j might be nice for the network of connections of people and organizations.

## Terminology

Some important terms here, because I didn't only use them in the DB but actually all throughout the application, so...

* **Organ** ... this is sort of the basis for both people and organizations.
* **Person** ... a natural person.
* **Organization** ... an organization (any sort of organized group really).
* **Relation** ... a connection between *two people* (no organizations here).
* **Membership** ... a membership of an *Organ* (Person, Organization, etc.) in some *Organization*.
