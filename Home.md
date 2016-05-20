Welcome to the botlab wiki!

## Milestones:

* Command line interface for virtual environment management
  * Creation of the environment
  * Dependency installation
  * Source folder creation
  * Simple template creation

* Design project layout
  * Config files
  * Project files structure
  * Entry point

* i18n
  * Choose the right library
  * Decide how to keep translations(e.g. separate text from button and etc.)

* Session management
  * Retreival
  * Storage
  * Session includes: state, tgId, language, timezone and etc.

* Storage
  * Configuration(inc. internal tables for framework)
  * Interface to interact with developers(CRUD)

* Timezone/Language/Location retreival(developers => Worldwide, customer decides in particular)
  * Timezone/location are optional
  * Multilanguage is required(the choice of languages is up to customer)

* Analytics/CRM
  * Sales Funnel
  * A/B test(?)
  * Active users
  * Activity of users in time scale

* Logging
  * Log(id, title, value, timestamp)

* Payments
  * By url(in browser)
  * By card(in bot; negotiations with banks)
