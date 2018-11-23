OneGenE-tool uses two libraries in Python: Pickle and Bokeh.

**Pickle** is a Python module that serialize and deserialize structured data. In this tool was used to make faster the input of the expansion lists of the organism genes. More info on [Python documentation](https://docs.python.org/3/library/pickle.html).

**Bokeh** is a Python visualization library for the development of interactive data visualization tools. It also comes with an optional server component, Bokeh Server, that enable you to create stand-alone applications. The architecture of Bokeh allow the creation of high-level “model objects” in Python that can then be converted to a JSON format. JSON objects are then used by the client library BokehJS to create dynamic and interactive visualization in the browser.
The application code is executed in the Bokeh server every time a new connection is made, creating the new Bokeh Document that will be synchronized with the browser. The application code also sets up each callbacks that should be run whenever a property changes.
See the documentation of [Bokeh](https://bokeh.pydata.org/en/latest/docs/reference.html).

