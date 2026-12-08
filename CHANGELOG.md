# Change Log

# 1.73.4
- Bump dependenecies

# 1.73.3
- Return id for conditional format presets
- Added missing datatypes in settings shacl
- Made value field optional for conditional format preset

# 1.73.2
- Preserved alternate-day recurrence when extending the rolling 30-day task-generation window, preventing tasks from becoming daily
- Restricted fixed-date generation to the active generation window, preventing previously generated tasks from being duplicated
- Added validation for weekly recurrence intervals to prevent invalid schedules from causing an infinite generation loop

# 1.73.1

- Fixed optional nested array SHACL fields not being picked up
- Added SHACL shapes for conditional cell formatting

# 1.73.0

- Added conditional formatting routes to get and update preset options
  
# 1.72.1

- Extended concept route to return single class as an option

# 1.72.0

- Added route to update lexoranks
- Added route to retrieve tasks with lexoranks

# 1.71.1

- Fixed deletion of optional SHACL nested fields for delete and update operations
  
# 1.71.0

- Added a new route route to toggle the high priority state of a service task
- Added a `priority` column to the outstanding, scheduled, and closed task listings

# 1.70.0

- Extended sparql virtual rules for lifecycle events as a parallel call
- Refactor code to improve parallelisation capabilities for events

# 1.69.2

- Refactor so that virtual fields are given the virtual type

# 1.69.1

- Fixed class query clause for being too restrictive and being redundant

# 1.69.0

- Extended to support exclusionary filters

# 1.68.1

- Fixed conflict checks for task completion to continue when no conflicts are detected

# 1.68.0

- Batched SHACL SPARQL construct rule evaluation and inferred triple insertion across instances

# 1.67.0

- Batched order event generation of approved contracts
- Batched order event generation of ongoing contracts

# 1.66.0

- Added conflict handling for complete only if a conflict parameter is sent and set to true

# 1.65.0

- Improved bulk task assignment by batching previous event lookup, deletion and instantiation
- Batched activity logging after all task updates succeed

# 1.64.4

- Substituted hard-coded branch inference logic with custom SPARQL query

## 1.64.3

- Fixed query of array properties of events

## 1.64.2

- Fixed duplicate keys in sorting

## 1.64.1

- Fixed scheduled tasks not working when authentication is enabled due to missing credentials
- Consolidate scheduled tasks

## 1.64.0

- Added a new route to support sync of instances into the client side
- Extended account filters to work as a sync endpoint for customer account instances in the client side

## 1.63.0

- Introduced revert status route for cancelled, reported and voided tasks

## 1.62.1

- Improved performance of filtering event properties

## 1.62.0

- Improved performance of event query

## 1.61.1

- Fixed WKT regex

## 1.61.0

- Introduced new void status

## 1.60.1

- Fixed invoice form query

## 1.60.0

- Improved performance of event query

## 1.59.1

- Fixed job termination error due to missing timestamp for oustanding task query

## 1.59.0

- Modified outstanding task API to accept timestamp from calling code

## 1.58.3

- Fixed optional billing parameters that breaks further updates or price adjustments

## 1.58.2

- Fixed schedule update

## 1.58.1

- Code optimisations
- Fixed missing invoiced status

## 1.58.0

- Re-factored task query to run in parallel for faster query performance

## 1.57.1

- Store SHACL endpoint in memory instead of cache

## 1.57.0

- Fixed filtering of time datatype

## 1.56.0

- Added optional dependency check before deleting instances

## 1.55.0

- Inlined the service-execution schedule into the contract lifecycle template so drafting a contract instantiates the lifecycle and its schedule in a single knowledge-graph write (separate `lifecycle_regular_schedule` and `lifecycle_ad_hoc_schedule` templates selected by schedule type)

## 1.54.0

- Re-factored lifecycle event property filtering and sorting mechanism

## 1.53.1

- Fixed broken terminate contracts function
- Fixed broken archived contract query

## 1.53.0

- Combined contract creation, draft lifecycle and pricing assignment into a single `POST /contracts/draft` request
- Combined contract update, draft lifecycle and pricing update into a single `PUT /contracts/draft` request
- Updated documentation

## 1.52.2

- Fixed instantiation of service exemption events
- Added missing filters for service exemption events
- Updated documentation

## 1.52.1

- Updated lifecycle query statement to improve performance

## 1.52.0

- Tasks are now continued on the current day instead of next working date
- Removal of order enums

## 1.51.6

- Ensure connections through FedX are closed on completion
- Added timeout to virtual threads

## 1.51.5

- Fixed assignment, completed, cancelled, and reported filters

## 1.51.4

- Default to tomorrow when cloning contracts

## 1.51.3

- Removed translations for schedule type and pass the keys directly

## 1.51.2

- Fixed broken instantiation process with branches

## 1.51.1

- Combine VALUES clause for event id and id to improve speed

## 1.51.0

- Extended filters for numeric filters

## 1.50.3

- Added a flag to disable tracking for price adjustments

## 1.50.2

- Fixed multi-line and slashes in string filters for sparql query

## 1.50.1

- Execute sequential independent queries in parallel to improve performance
- Code formatting

## 1.50.0

- Bump to Java 25 and Spring 4
- Code formatting

## 1.49.0

- Fixed default filter options for IDs and non-ID columns

## 1.48.2

- Added lazy initialisation for authentication

## 1.48.1

- Fixed the missing default filter options

## 1.48.0

- Extend update pricing model to contract route to allow simultaneous changes for multiple pricing model
- Retrigger accrual derivation for affected tasks that have yet to be invoiced

## 1.47.0

- Refactor the changelog mechanisms to provide translation messages based on request locale

## 1.46.0

- Added date filtering capabilities

## 1.45.2

- Fixed calculation of dates based on recurrence rule

## 1.45.1

- Fixed the generation of delete query for number literals

## 1.45.0

- Added account flagging functionality

## 1.44.6

- Return form for exempting task from filling

## 1.44.5

- Fix instance query to only return the lowest class

## 1.44.4

- Fix to ensure the associated column metadata is returned from the query generated and prevent hidden interactions

## 1.44.3

- Fix reschedule after changing design for lifecycle occurrences

## 1.44.2

- Fix to prevent duplicate column metadata due to presence of arrays in different stages

## 1.44.1

- Fix to ensure optional fields are derived from min count of the field shape itself

## 1.44.0

- Added bulk assignment endpoint
- Return dispatch metadata in columns

## 1.43.1

- Added new option to waive billable of a task

## 1.43.0

- Consolidated route to get count into get instances route to reduce API calls
- Returned column metadata separately from the instances
- Improved speed by removing the need to order all instances and general code simplifications
- Fixed return of array fields when they are grouped
- Fixed ordering based on shacl shape

## 1.42.3

- Extend cloning jobs with direct disposal branch

## 1.42.2

- Fix to include null checks for previous occurrence retrieval to prevent accrual from failing

## 1.42.1

- Allow users to update the pricing model for the contract at the draft stage

## 1.42.0

- Standardised all task actions to follow the order received id

## 1.41.5

- Fixed contract duplication to work with new array structure

## 1.41.4

- Fixed to prevent users from assigning invalid pricing models with conflicting periods to a contract

## 1.41.3

- Fixed filter options for shacl property group with an active filter in the same group
- Fixed filter options for a branch-specific field within the shacl property group

## 1.41.2

- Fixed default date range for closed tasks based on schedule type

## 1.41.1

- Fixed out of memory error for virtual SHACL rules

## 1.41.0

- Extended pricing models to work with and check for validity period
- Changed pricing model assignment to contract route from `PUT` to `POST`
- Revised documentation for pricing model
- Improve handling of SHACL property groups with arrays and branches
- Fixed form SHACL query for getting min and max count of SHACL property groups

## 1.40.4

- Fixed the Final Remarks filter in the Jobs (Archive)
- Aligned closed task and invoice form table to behave the same with the filtering

## 1.40.3

- Fixed filters for schedule type

## 1.40.2

- Show closed details for billable tasks

## 1.40.1

- Fixed retrieval of fixed date schedule

## 1.40.0

- Simplify naming conventions for existing reporting routes
- Added a route to get billable tasks for invoice generation
- Added a route to submit invoice form to generate invoice instance
- Extended an invoiced status for billable tasks that are included in an invoice
- Document the recommendation for a invoice shape

## 1.39.2

- Fixed deletion of array fields so that the statements linking to main instance is grouped together

## 1.39.1

- Fixed retrieval of array fields for multiple array groups
- Fixed deletion of array fields for multiple array groups
- Fixed service cost breakdown not having any invoice lines

## 1.39.0

- Removed billing activities, non-billable, billable changelog routes
- Added a service task route to accrue billable details
- Updated the billable details to follow the latest ontology representation
- Fix to exclude unbound variables in SHACL derivation using CONSTRUCT

## 1.38.0

- Modified invoice form route to always expect ID
- Modified invoice creation route to invoice update route (POST to PUT)
- Modified SHACL array variable handling

## 1.37.1

- Ignores the default id when checking if variable exist in virtual query
- Simplify variable checks for virtual query inclusion

## 1.37.0

- Modified the required bill setup
- Modified the response for bills to only reflect charges and discounts
- Added ordering capabilities for bill charges

## 1.36.0

- Extended SHACL derivation to enable virtual rules

## 1.35.2

- Fix white spaces in variables for search routes

## 1.35.1

- Fix remaining routes to fetch SHACL rules and shape from the standalone SHACL namespace

## 1.35.0

- Breaking Change: split SHACL namespace as a standalone name from the other namespaces

## 1.34.0

- Fixed rescheule task route

## 1.33.3

- Fixed approval of fixed date service

## 1.33.2

- Fixed filter options query for account options to exclude iri variable

## 1.33.1

- Fixed filter options query to exclude iri variable to allow unique results

## 1.33.0

- Extended get all instances route with pagination and search capabilities
- Extended get all instances with a target parent route with pagination and search capabilities

## 1.32.0

- Added a route to reschedule tasks
- Fix recurrence in task.sparql

## 1.31.0

- Added capabilities to track modifications to the instances
- Added route to get changelog for the instances

## 1.30.0

- Closed tasks are based on closed date

## 1.29.0

- Extended access to authenticated Redis stores

## 1.28.4

- Only execute SHACL construction if there are data to be added

## 1.28.3

- Fixed OPTIONAL clause stripping for multiline filter statement

## 1.28.2

- Fixed active contract order date query for scheduled dynamic order generation task

## 1.28.1

- Fixed expired contract query for scheduled archiving task

## 1.28.0

- Modified SHACL construction rules to apply on limited instances IRIs

## 1.27.1

- Fixed to not return discounts if both discounts and charges are not included in bill

## 1.27.0

- Refactored transaction record route to be updated over being added
- Extended billing activity route to retrieve billing status
- Added route to retrieve bill details

## 1.26.0

- Modified SHACL construction rules to only apply to the target instance

## 1.25.0

### Changes

- Added routes for billing functionality

### Bug fixes

- Ignores empty language tag when parsing rules
- Array fields are only parsed within array groups for JSON-LD, and they may or may not include the group name in the JSON-LD target for replacements

## 1.24.1

- Fixed the bug in the union issue on the table query

## 1.24.0

- Extended contract termination route to auto-update related tasks

## 1.23.1

- Fixed bug with cloning jobs with branching type

## 1.23.0

- Fixed bug with delete and update to identify optional parameters correctly

## 1.22.1

- Fixed bug with filter options of event ID

## 1.22.0

- Added new fixed date schedule type for contracts

## 1.21.2

- Fixed bug with filtering pending job requests by status
- Fixed bug where delete template uses id0 for the identifier instead of the first id

## 1.21.1

- Added a route to get current task details

## 1.21.0

- Enforced `branch_add` and `branch_delete` parameters to support add, delete, and edit operations.
- Support branch usage when cloning contract with new parameters

## 1.20.1

- Only generate orders up to 30 days in future
- Added scheduled task to generate orders of active contracts to be up-to-date to 30 days in future

## 1.20.0

### Changes

- Extended contract cloning to keep schedule details
- Improved cloning performance

## 1.19.1

### Changes

- Implemented caching to support performance improvements

## 1.19.0

### Changes

- Implemented server-side pagination and filters
- Added routes for retrieving count and filter options

## 1.18.1

### Changes

- Allow customised JSON-LD for cancelled job and job with issue to be used

## 1.18.0

### Changes

- Added a route to copy contracts X number of times based on parameter
- Added an `@optional` key in JSONLD to denote optional parameters

## 1.17.0

### Changes

- Extended contract commence route to allow users to commence multiple contracts
- Refactored the draft contract reset route into a new reset route to reset multiple contracts

## 1.16.2

### Changes

- Provide a custom data property for text area inputs

## 1.16.1

### Bug fixes

- Fix to update date modified for draft contract changes

## 1.16.0

### Changes

- Added lock mechanism for most routes
- Added checks to prevent duplicate approval, modifications of approved contracts, and scheduling a duplicate task entry on next working date

## 1.15.3

### Changes

- Added date provenance for draft and active contracts using date time values
- Date to execute task is now retrieved only from the order created occurrence date

## 1.15.2

### Changes

- Added ordering for form branching

## 1.15.1

### Bug fixes

- Fix form branching to be compliant with `sh:and` constraints and group them

## 1.15.0

### Changes

- Extended to include perpetual service type
- General code maintenance

## 1.14.0

### Changes

- Changes to requirements: SPARQL endpoints **MUST** have inference enabled
- Refactor agent to work with inference engine to find subclasses rather than relying on `rdfs:subClassOf*`
- If inference is not enabled, some desired results may not be returned

## 1.13.1

### Changes

- Hides any group fields
- Add function to clean up previous derivations before adding new derivations
- General code maintenance

### Bug fixes

- Fixed amending of completed assignments and completion details
- Fixed saving of completion details
- Fixed retrieval of previous details, especially within `sh:node` groups
- Fixed derivation of literals

## 1.13.0

### Changes

- Added statuses for draft contract to differentiate pending and amended draft contracts
- Added a route to reset amended statuses back to pending
- Modified dispatch assignment behaviours so that dates will follow the previous dates instead of being updated to today
- General code maintenance

## 1.12.4

### Bug fix

- Array replacement objects are correctly parsed for deletion

## 1.12.3

### Bug fix

- Fix the bug for missing dispatch details when duplicating tasks

## 1.12.2

### Bug fix

- Allow users to specify alternate labels for classes in queries

## 1.12.1

### Changes

- Refactor query generation to implement RDF4J SparqlBuilder
- Improve DELETE query template to utilise variables instead of exact instance matches
- Improve logging statement for missing fields

## 1.12.0

### Features

- Added a route to continue task on the next working day
- Added default `log4j.properties`
- Updated the standard `complete` and `dispatch` JSON-LD

## 1.11.0

### Features

- Standardised the predicates of identifiers using `dcterm:identifier` by default
- Include an ID property shape by default for form templates
- Id will be instantiated by default for all new instances
- Update queries to retrieve by this ID property instead of using `FILTER`

### Bug fix

- Fixed mismatched queries with different IDs and IRIs

## 1.10.0

### Features

- Added a saved route to save completion data if required
- Extended SHACL rules for service lifecycle
- Increase filter ID accuracy with REGEX instead of STRENDS

### Bug fix

- Fix query for mixed endpoints
- Fix the query to return only the event for the specific date for the target contract
- Updated stack client version and package registry

## 1.9.2

### Bug fix

- Cancel, report, assign, and complete actions are now instantiated with the current date whether for adding or updating

## 1.9.1

### Features

- Update translations

## 1.9.0

### Features

- Changed tasks route for a specific date into outstanding, scheduled, and closed routes
- API version is directly extracted from `pom.xml` to remain updated

## 1.8.2

### Features

- Users can set a default value for each form field in the SHACL shapes

### Bug fix

- Fixed optional IRI fields being added as blank nodes

## 1.8.1

### Bug fix

- Fixed translated german status being uppercase

## 1.8.0

### Features

- Added translations for the backend
- Restructured JSON body for responses to follow the Google API style guide
- Removed deprecated csv and calculation route
- Improved security configuration

## 1.7.0

### Features

- Added authentication workflows
- Added role-based data access functionality

## 1.6.1

### Features

- Use exact ID matching instead of STRENDS qualifiers for both IRI and string literal matching

## 1.6.0

### Features

- Modified the requirements to group arrays in SHACL constraints
- Simplified the code for generating queries
- Simplified the dynamically generated SPARQL queries for branches, arrays, and groups
- Complete task is changed from a POST to PUT route

## 1.5.2

### Features

- Added derivation of additional triples when instantiating triples through SHACL rules

## 1.5.1

### Features

- Add query statement to extract steps from the SHACL constraints

## 1.5.0

### Features

- Improved the retrieval of order dispatch details
- Added the retrieval of the order completion records as a form and individually
- General code improvements to consolidate code and separate concerns

### Bug Fixes

- Fix calculation requiring exact match for parameter names that are nested

## 1.4.2

### Bug Fixes

- Fix failure to ignore missing order key when optional

## 1.4.1

### Bug Fixes

- Fix the inability to complete tasks due to wrong event query

## 1.4.0

### Features

- Added more informative task details
- Added logging of queries before execution
- Added simple unit tests
- General code improvements

## 1.3.0

### Features

- Added form branch capability
- Added form array fields capability
- Enable an array of values for the `sh:in` property for forms
- General improvements to query generation for GET and DELETE queries
- Added sample pricing model configurations

### Bug Fixes

- Fix lifecycle related queries not returning the right occurrences

## 1.2.2

### Features

- Simplifies dependent form fields

### Bug Fixes

- Fix conflicting independent form fields with similar names

## 1.2.1

### Bug Fixes

- Fixes error when retrieval form template with no default values for dispatch
- Fixes error for accepting the wrong field parameter when instantiating

## 1.2.0

### Features

- Added capabilities to manage lifecycle states and transitions

## 1.1.0

### Features

- Extension of search functionality to general data and time series
- Added geocoding capabilities

## 1.0.0

### Features

- Introduced the initial version of VisBackend Agent to add, delete, update, or get instances within the registry using SHACL
