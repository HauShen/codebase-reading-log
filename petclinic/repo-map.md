# Spring PetClinic — repo map

Date: 19–20 Dec 2026 · Time to get running: TODO (app startup alone: about 25 s)

## Run it
- Java 21 (Eclipse Temurin), Maven wrapper, IntelliJ IDEA 2026.3.1, default in-memory H2 database
- Run: open `PetClinicApplication` in IntelliJ and choose **Debug** (or run `.\mvnw.cmd spring-boot:run`), then open `http://localhost:8080`
- Added to `application.properties` to see each SQL query and the values that fill its `?`:
  - `spring.jpa.show-sql=true`
  - `logging.level.org.hibernate.orm.jdbc.bind=TRACE`
- Setup: updated IntelliJ from 2022.3.1, which is older than Java 21
- TODO: any other problems you hit, and how you fixed them

## What it does
TODO: two sentences in user terms. Who uses this app, and what can they do with it? (Look at the menu bar.)

## Modules
TODO: open each package folder in IntelliJ and look at the class names.

| Package | Owns | Key classes |
| --- | --- | --- |
| `owner` | TODO | `Owner`, `Pet`, `OwnerController`, `OwnerRepository` |
| `vet` | TODO | TODO |
| `system` | TODO | TODO |
| `model` | TODO | TODO |

## A request, end to end: Find Owners
Searching for `Davis` on the Find Owners page:

`GET /owners?lastName=Davis` → `OwnerController.processFindForm` → `findPaginatedForOwnersLastName` → `OwnerRepository.findByLastNameStartingWith` → tables `owners`, `pets`, `visits`

Three SQL queries run:

1. **`owners`:** finds owners whose last name starts with the search text, at most 5 per page (values `Davis%` and `5`). Spring Data writes this query from the method name `findByLastNameStartingWith`, and the `5` is `pageSize` in `OwnerController`. Result: owners 2 and 4, Betty and Harold Davis.
2. **`pets`:** gets the pets of the owners from query 1 (`owner_id` 2 and 4). It runs because `Owner.pets` is `EAGER`, so pets are loaded at the same time as their owners. Because `hibernate.default_batch_fetch_size=16` is set in `application.properties`, Hibernate loads the pets of up to 16 owners in one query, which is why it has 16 `?`. Without that setting it would run one query per owner (the N+1 problem). Result: pets 2 and 5, Basil and Iggy.
3. **`visits`:** gets the visits of the pets from query 2 (`pet_id` 2 and 5). It runs because `Pet.visits` is also `EAGER`. Result: no rows, because the sample data only has visits for pets 7 and 8.

**Finding:** the owner list page shows pets but never visits, so query 3 is wasted work on this page. `EAGER` can't tell pages apart: every page that loads a pet also loads its visits. `LAZY` would load visits only when a page uses them, but needs more care in the code.

## Where things live
- Config: `src/main/resources/application.properties`
- DB schema and sample data: `src/main/resources/db/h2/` (`schema.sql`, `data.sql`), with `mysql/` and `postgres/` versions beside it
- Tests: TODO
- Templates: TODO (hint: `initFindForm` returns `"owners/findOwners"`. Where is that file?)

## Still don't understand
- Why is there an `Owner` object in `processFindForm` during a search, when I only typed a name?
- The search returns a `Page`, which needs the total number of matches, but no `select count(*)` ran. Why not?
