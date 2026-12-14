# Notes for writing tests

Tests share state per class and per xdist worker, so most flaky failures come from a test leaving something behind.

- Create files under `self.mkdtemp()`, a per-test directory. `self.tempdir` is shared by the whole class, so a fixed name there breaks when another test uses it or the test runs twice. Grep tests/ for a new file name before using it.
- `BleachbitTestCase` points `bleachbit.options_dir` at the class tempdir; `setUp()` snapshots bleachbit.ini and `tearDown()` puts it back and reloads the options. An override of either must call `super()`.
- Any other file written into `bleachbit.options_dir` needs `self.addCleanup()` to remove it, especially deliberately corrupt ones: they break later tests in the class. A throwaway `Options()` needs `cancel_pending_flush()`, or its timer writes the file after the test.
- A test whose code path may log a path with a lone surrogate needs `@pytest.mark.no_xdist` (see setup.cfg). Check every logger call on the path, not only the function under test.
- A test that iterates `Wipe.wipe_path()` must patch `bleachbit.Wipe.time.time` with `itertools.count(0, 3)`, or it writes zeros for two seconds before the first yield.
- Network: mock the download when the content doesn't matter. When it does, `skipTest()` on `bleachbit.Network.RequestException`. Patching a module constant does not change a default argument that was bound at import, e.g. `Chaff.download_models(models_dir=DEFAULT_MODELS_DIR)`.
- Some TestFileUtilities tests patch `IS_WINDOWS=True` on Linux and macOS. Code on the Windows path must cope with missing win32 modules and must not cache results across tests.
- When inserting a test above or below another one, keep each decorator with its own test, then check for a doubled decorator line.
- Use owner-only modes such as `0o400`/`0o700` in tests, or build them from `stat` constants. CodeQL flags an integer literal with any group or other bit.
- GTK tests skip without GTK through `HAVE_GTK = is_gtk_available()` (`bleachbit.GtkShim`), as in TestGUI.py. Platform-only tests use the helpers in tests/common.py (`skipIfWindows`, `skipUnlessWindows`, ...).
