Task backlog for achieving a series of functional milestones within the DataLab (notebook) Server

# Functional end-to-end

## User goals
* User can execute python code from within the UI and see the output/result of the executed code statement(s)

#### Limitations
* UI supports a single cell (static format)
* No persistence of underlying notebook

## Tasks

#### Client-side

* ~~Client-side dependency management~~
  * ~~Provides dynamic/on-demand loading of client-side components~~

* ~~Minimal code cell widget~~
  * ~~Provides a code editing region~~
  * ~~Provides a rich output region, minimally supporting HTML~~

* ~~Minimal UI/page scaffolding~~
  * ~~Organize page content into common header/main content regions~~
  * ~~Provides page chrome and base styling for content~~

* Minimal notebook page controller
  * Sets up UI event handling for the page
  * Forwards/translates UI events to DataLab server client
  * Translates events originating from DataLab server (via client) to UI updates
  * Manages sub-controllers/directives for necessary page components (cells, controls, etc.)

* Minimal DataLab server client
  * Implements client-server messaging protocol (client-side part)
  * Manages websocket connections to server


#### Server-side
* ~~Minimal kernel client~~
  * ~~Implements IPython kernel messaging protocol~~
  * ~~Manages kernel process lifecycle~~
  * ~~Manages zmq sockets for shell and iopub channel kernel communication~~

* Minimal kernel manager
  * Manages N kernels (via kernel clients)
  * Provides kernel resource management (create/list/get/destroy) (NodeJS) API
  * Exposes a kernel HTTP API for CRUD operations on kernel resources

* Minimal message broker
  * Maintains mapping of (user) sessions to kernels
  * Forwards incoming events/messages between user sessions and kernels
  * Provides hooks for server-side plugin components

* Minimal user session manager
  * Manages N user sessions (via websocket clients)
  * Provides user session resource management (create/list/get/destroy) (NodeJS) API

* Minimal user session client
  * Implements client-server messaging protocol (server-side part)
  * Manages websocket connections for a single user session



# Notebook management/persistence

## User goals
* User notebooks are persisted to an external service (e.g., GCS, hosted git repo)
* User can enumerate their notebooks within the DataLab UI and open any one for editing
* User can create/delete notebooks from within the DataLab UI
* User can import/export notebooks via persistence service (e.g., within GCS UI)

# Dynamic notebook cells

## User goals
* User can add/remove/re-order cells as desired and execute any particular cell at-will (in any order)
* User can create/modify Markdown-based documentation cells within DataLab UI


----
###### *No implicit priority ordering beyond this marker*
----

# Multi-kernel support

## User goals
* User can have any number of notebooks open on the VM and work with them simultaneously.

# Multi-language support

## User goals
* User can work with at least one other language besides Python in their notebooks

