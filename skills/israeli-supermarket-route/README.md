# israeli-supermarket-route

Send your agent a shopping list and get it back sorted by the walking order of your supermarket branch in Israel, with tickable checkboxes.

- **Branch already mapped?** The list follows that branch's route, with nothing to describe.
- **New branch?** Describe it in one sentence, for example "produce at the entrance, then dairy, frozen at the end", and get a share line, so the next shopper there gets the route ready.

**The skill itself is in Hebrew**, since it talks to Israeli shoppers. The shared map of branches is in [data/stores.md](data/stores.md).

```
npx skills add matipojo/skills --skill israeli-supermarket-route
```
