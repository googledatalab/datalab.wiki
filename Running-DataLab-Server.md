## Running DataLab server locally

### Build
First, you'll need to build the server from source:
```
cd $REPO_DIR/sources;
./build.sh
```

### Run
The `datalab-server.sh` script will install the server's runtime dependencies from NPM, launch the server and finally open your default browser to the specified notebook path. For example, here's how you would launch the server pointing to the *An Introduction to Notebooks* notebooks.

Note: the launcher script doesn't handle url encoding of notebook path characters at the moment, so replace any spaces with `%20`.
```
cd $REPO_DIR;
./tools/datalab-server.sh "content/ipython/notebooks/An%20Introduction%20to%20Notebooks.ipynb"
```

## Filing Bugs
Please file any bugs using the labels `area.server` and `bug` in the issue tracker. For UI display bugs, screenshots are helpful for verifying. On OS X, you can screenshot the current window via `Cmd-Shift-4` followed by `Space` (saves screenshot to desktop by default).

## Known issues
* [Kernel processes persist after server process dies](https://github.com/GoogleCloudPlatform/datalab/issues/222)

* [Notebook toolbar display bug on small screen widths](https://github.com/GoogleCloudPlatform/datalab/issues/223)