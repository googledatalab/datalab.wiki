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

* ~~UI/page scaffolding~~
  * ~~Organize page content into common header/main content regions~~
  * ~~Provides page chrome and base styling for content~~

* ~~Code cell widget~~
  * ~~Provides a code editing region~~
  * ~~Provides a rich output region, minimally supporting HTML~~

* Notebook page controller
  * Sets up UI event handling for the page
  * Forwards/translates UI events to DataLab server client
  * Translates events originating from DataLab server (via client) to UI updates
  * Manages sub-controllers/directives for necessary page components (cells, controls, etc.)

* DataLab server client
  * Implements client-server messaging protocol (client-side part)
  * Manages websocket connections to server


#### Server-side
* User connection
  * Implements client-server messaging protocol (server-side part)
  * Manages socket.io connections for a single user connection

* User connection manager
  * Manages the set of active user connections
  * Handles connection lifecycle (wraps socket.io bits) and sets up connection event handling

* Session
  * Binds together a user connection and a kernel connection and routes messages through the message broker

* Message broker
  * Establishes new sessions and maintains the set of active sessions
  * Provides hooks for message middleware (e.g., for logging/tracing/etc.)

* ~~Kernel manager~~
  * ~~Manages N kernels (via kernel clients)~~
  * ~~Provides kernel resource management (create/list/get/destroy) (NodeJS) API~~
  * ~~Exposes a kernel HTTP API for CRUD operations on kernel resources~~

* ~~Kernel client~~
  * ~~Implements IPython kernel messaging protocol~~
  * ~~Manages kernel process lifecycle~~
  * ~~Manages zmq sockets for shell and iopub channel kernel communication~~


# Notebook management/persistence

## User goals
* User notebooks are persisted to an external service (e.g., GCS, hosted git repo)
* User can enumerate their notebooks within the DataLab UI and open any one for editing
* User can create/delete notebooks from within the DataLab UI
* User can import/export notebooks via persistence service (e.g., within GCS UI)

## Tasks

#### Client-side
* Notebook index/navigation page (i.e., /notebooks)
  * Enumerates links for the notebooks/content available within the DataStudio project
  * Provides per-notebook kernel shutdown controls
  * Provides notebook resource management UI (CRUD)

#### Server-side
* Notebook/content manager
  * Provides resource management NodeJS API for notebooks/content (CRUD)
  * Exposes a notebook HTTP API for CRUD operations on notebooks
  * Uses GCS for notebook/content persistence

# Dynamic notebook cells

## User goals
* User can add/remove/re-order cells as desired and execute any particular cell at-will (in any order)
* User can create/modify Markdown-based documentation cells within DataLab UI

## Tasks

#### Client-side
* Notebook controller
  * Manages modifications to the state of the notebook JSON data structure
  * Supports adding/removing cells via UI control(s)
  * Support re-arranging cells via some UI control(s)

* Markdown cell widget
  * Supports writing Markdown content within a text editor region
  * Renders Markdown to HTML
  * Can transition between edit/view modes (and back)

* Code cell widget
  * Supports (generic) cell-level controls
    * Execute
    * Clear output



----
###### *No implicit priority ordering beyond this marker*
----

# Multi-language support

## User goals
* User can work with at least one other language besides Python in their notebooks

# Dataflow authoring support
TODO


# Miscellaneous tasks
Work that hasn't been slotted into a particular functional milestone.

#### Client-side

* Notebook editor page toolbar
  * Provides layout/slots for notebook-level controls/widgets
  * Directives/controllers for implementing notebook-level controls
    * Execute
    * Test
    * Clear all outputs
    * Custom action
    * Kernel status indicator

#### Server-side

* Kernel client
  * Supports health checking (heartbeat channel)
  * Supports  kernel control channel



