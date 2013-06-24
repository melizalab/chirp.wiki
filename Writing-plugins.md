For users interested in extending the functionality of the comparison algorithm, plugins can be supplied by external packages using Python's *pkg_resources* entry points. Comparison methods should register a class under the entry point `chirp.compare.method`. Consult the source for the  [chirp.compare.base_comparison](chirp/compare/base_comparison.py) module to see the interface this class should implement.

Additional storage formats can be provided using the `chirp.compare.storage` entry point; consult [chirp.compare.file_storage](chirp/compare/file_storage.py) and [chirp.compare.sqlite_storage](chirp/compare/sqlite_storage.py) for examples.

If the plugin is installed correctly it should be listed in the dropdown menu of the batch comparison dialog, or in the list of available comparisons methods you get from `ccompare -h`. This functionality is not available with the standalone versions of the program.
