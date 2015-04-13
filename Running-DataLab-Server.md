## Running DataLab server locally

### Build
First, you'll need to build the server from source:
```
cd $REPO_DIR/sources;
./build.sh
```

### Run
The `datalab-server.sh` script will install the server's runtime dependencies from NPM, launch the server and finally open your default browser to the specified notebook path. For example, here's how you would launch the server pointing to the *An Introduction to Notebooks* notebooks.

#### Launch server to edit an existing .ipynb
Note: the launcher script doesn't handle url encoding of notebook path characters at the moment, so replace any spaces with `%20`.
```
cd $REPO_DIR;
./tools/datalab-server.sh "content/ipython/notebooks/An%20Introduction%20to%20Notebooks.ipynb"
```

#### Create a new .ipynb on demand
Because the DataLab server lacks a file browser to create new `.ipynb`s at the moment, you can type an arbitrary notebook path into the browser, refresh the page, and get a clean starter notebook. 

For example, to create a notebook called `foo.ipynb`, you can navigate to this url (assuming the server is already running): 

`http://localhost:9000/#/notebooks/foo.ipynb`

**(make sure to refresh the page after entering the url)**.

## Filing Bugs
Please file any bugs using the labels `area.server` and `bug` in the issue tracker. For UI display bugs, screenshots are helpful for verifying. On OS X, you can screenshot the current window via `Cmd-Shift-4` followed by `Space` (saves screenshot to desktop by default).

## Known issues
* [Kernel processes persist after server process dies](https://github.com/GoogleCloudPlatform/datalab/issues/222)

* [Notebook toolbar display bug on small screen widths](https://github.com/GoogleCloudPlatform/datalab/issues/223)