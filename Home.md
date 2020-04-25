
Welcome to the Manual/Wiki for the Hapi REST Server Template. These files should updated whenever we merge to master, and be in sync between:
 - The README files in the repo,
 - The Github Wiki, and
 - The generated doc site served when running the server


We use a Github Action to accomplish this. The action is executed on merge to the `master` branch and defined inside of the `./.github/workflows/` directory([github](https://github.com/devlinjunker/template.node.hapi/tree/master/.github/workflows)) (along with all other github actions) that calls a script([github](https://github.com/devlinjunker/template.node.hapi/tree/master/scripts/actions)) in our `scripts/actions` directory.

The script retrieves the following markdown files (defined in `./.esdoc.json`) and copies them to a temporary directory, then uses the [wiki-page-creator-action](https://github.com/marketplace/actions/wiki-page-creator-action) to update the wiki.

### Table of Contents

- [Setup](0-setup.md) - dependencies and how to install and start development (eventually
production?)
- [Entry Point](1-entry.md) - How we start and setup the server process to handle requests
- [Controllers](2-controllers.md) - mappings from url endpoints to methods for handling requests
- [Dataservices](3-dataservices.md) - classes/methods that connect to external services or datastores
- [Helpers](4-helpers.md) - classes that are used frequently for interacting with other systems/tools
- [Logging](5-logging.md) - Explains how logs works and how to add/view them as a developer
- [Git Hooks](6-scripts.md) - Notes about workflow enforcements
- [Test](7-test.md) - files used to run the unit tests (eventually automated tests)

.
