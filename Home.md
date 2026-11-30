# NRE Portal

Cantonal portal for tracking **new renewable energies** (NRE): production, power, installation map and registration of private installations.

## Useful links


| | |
|---|---|
| Application (production) | https://nreportalprod-web-f8eqancnfqf2fsc4.norwayeast-01.azurewebsites.net/ |
| API | https://nreportalprod-api-gbhjapdahcbag8ej.norwayeast-01.azurewebsites.net/api/ner/sources |
| Board (backlog, roadmap, bugs) | https://github.com/users/theomayoraz30/projects/1 |
| CI/CD | [Actions tab](https://github.com/theomayoraz30/NREPortal/actions) |
| Report a bug | [New issue → Bug report](https://github.com/theomayoraz30/NREPortal/issues/new/choose) |


## Architecture

- **NREPortal.Web**: user interface (ASP.NET Core, .NET 10)
- **NREPortal.API**: REST API
- **NREPortal.DAL**: data access (Entity Framework Core, embedded SQLite database)
- **\*.Tests**: unit tests for the three layers

## How we work

1. Every task is an issue on the board, linked to a sprint and a milestone.
2. Work is done on a branch (`feat/...`, `fix/...`), never directly on `main`.
3. A pull request to `main` triggers the build and tests; merging is only possible when everything is green.
4. Every merge into `main` is automatically deployed to Azure App Service.

See also: [[DTS Process]]