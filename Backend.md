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

And here is how these objects and many more are currently connected in the database - I'm also not quite satisfied with the ER model, so I'll probably change some things here in the future as well. (You can find the entire definition script [`define.sql`](https://github.com/MattMoony/glass-pane/blob/master/db/define.sql) in the repo as well).

![ERD](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/erd_datagrip.png)

## Tech

I already mentioned I'm using an SQL db - currently it's Postgres to be precise. Plus, I'm using [Supabase](https://supabase.com/) for hosting rn, since it's just really easy and was a way for me to quickly launch stuff.
