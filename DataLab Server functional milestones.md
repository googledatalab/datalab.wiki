## Functional end-to-end

#### User goal
* User can execute python code from within the UI and see the output/result of the executed code statement(s)

#### Limitations
* UI supports a single cell (static format)
* No persistence of underlying notebook
* Single user session
* Single kernel instance

## Notebook persistence and import/export

#### User goal
* User notebooks are persisted to an external service (e.g., GCS, hosted git repo), allowing user to export/import their notebooks

## Dynamic notebook cells

#### User goal 
* User can add/remove/re-order cells as desired and execute any particular cell at-will (in any order)


----
###### *No implicit priority ordering beyond this marker*
----

## Multi-kernel support

#### User goal
User can have any number of notebooks open on the VM and work with them simultaneously.

## Multi-language support

#### User goal
User can work with at least one other language besides Python in their notebooks