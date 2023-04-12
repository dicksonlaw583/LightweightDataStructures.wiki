## Running the Test Suite

The source code of this library contains a self-testing suite. Simply clone the repository, open it in GameMaker Studio 2.3.7+, and run using F5 or F6. A passing result should result in a green background and no other popups. If you are running from the IDE, there will also be a debug message reading `Lightweight Data Structure tests done in xxx ms.`.

## Contributing to the Test Suite

To help prevent regressions, all contributions to the main repository must include corresponding tests. The tests are written using [GMAssert 2](https://github.com/dicksonlaw583/gmassert2).

- If you wish to add to or fix an existing data structure type, please add any additional tests to the end of `lds_test_<type>`.
- If you wish to contribute a new data structure type, please add a new script named `lds_test_<yourtype>` to the `LightweightDataStructures_test` group, and add a call to it to `lds_test_all`.
- Please test only the interfacing functions, not the internal data. This makes it easier to switch between algorithms later if warranted.