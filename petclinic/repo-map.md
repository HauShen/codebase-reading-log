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
PetClinic is a web app for the staff of a veterinary clinic. They can find, add and edit pet owners, manage each owner's pets, record visits, and see the list of vets.

### Pages and URLs

| Page or action | Method | URL |
| --- | --- | --- |
| Home | GET | `/` |
| Find owners form | GET | `/owners/find` |
| Owner search results | GET | `/owners?lastName={lastName}&page={page}` |
| Owner details | GET | `/owners/{ownerId}` |
| Add owner: form / save | GET / POST | `/owners/new` |
| Edit owner: form / save | GET / POST | `/owners/{ownerId}/edit` |
| Add pet: form / save | GET / POST | `/owners/{ownerId}/pets/new` |
| Edit pet: form / save | GET / POST | `/owners/{ownerId}/pets/{petId}/edit` |
| Add visit: form / save | GET / POST | `/owners/{ownerId}/pets/{petId}/visits/new` |
| Vet list page | GET | `/vets.html?page={page}` |
| Vet list as data (JSON or XML) | GET | `/vets` |
| Error page demo | GET | `/oups` |

- `/vets` has no link in the app. It is a REST endpoint for other programs: `@ResponseBody` makes Spring return the object as data instead of an HTML page, and the caller's `Accept` header decides between JSON and XML.
- The pet URLs in `PetController` start with `/owners/{ownerId}` because of the `@RequestMapping` on the class, so searching for `@GetMapping` alone shows only part of the URL.

## Modules
| Package | Owns | Key classes |
| --- | --- | --- |
| `owner` | Owners, their pets and the pets' visits: pages, validation and database access | `Owner`, `Pet`, `Visit`, `OwnerController`, `PetController`, `VisitController`, `OwnerRepository` |
| `vet` | Vets and their specialties: the list page and the `/vets` data endpoint | `Vet`, `Specialty`, `VetController`, `VetRepository` |
| `system` | TODO | `WelcomeController`, `CrashController`, `CacheConfiguration`, `WebConfiguration` |
| `model` | TODO | `BaseEntity`, `NamedEntity`, `Person` |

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
- Tests: `src/test/java/org/springframework/samples/petclinic/`, mostly in the same packages as the main code (for example `owner/OwnerControllerTests`)
- Templates: `src/main/resources/templates/`. A controller that returns `"owners/findOwners"` uses `templates/owners/findOwners.html`

## Still don't understand
- Why is there an `Owner` object in `processFindForm` during a search, when I only typed a name?
- The search returns a `Page`, which needs the total number of matches, but no `select count(*)` ran. Why not?
