TODO: re-rank these based upon OKR priorities

## Functional end-to-end

#### User goal
* User can execute python code from within the UI and see the output/result of the executed code statement(s)

#### Limitations
* UI supports a single cell (static format)
* No persistence of underlying notebook
* Single user session
* Single kernel instance

## Notebook management/persistence

#### User goals
* User notebooks are persisted to an external service (e.g., GCS, hosted git repo)
* User can enumerate their notebooks within the DataLab UI and open any one for editing
* User can create/delete notebooks from within the DataLab UI
* User can import/export notebooks via persistence service (e.g., within GCS UI)

## Dynamic notebook cells

#### User goal 
* User can add/remove/re-order cells as desired and execute any particular cell at-will (in any order)
* User can create/modify Markdown-based documentation cells within DataLab UI


----
###### *No implicit priority ordering beyond this marker*
----

## Multi-kernel support

#### User goal
User can have any number of notebooks open on the VM and work with them simultaneously.

## Multi-language support

#### User goal
User can work with at least one other language besides Python in their notebooks

