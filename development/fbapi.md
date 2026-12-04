# `firebird.driver.fbapi`

Source: `src/firebird/driver/fbapi.py`, relative to the repository root.

This is the low-level `ctypes` boundary. It defines Firebird C constants, structures, vtables,
and the `FirebirdAPI` loader. `get_api()` calls `load_api()` on first use; the loaded API
is cached in the module. An explicit filename, provider instance, or
`driver_config.fb_client_library.value` selects the client library before first load. Filenames
are wrapped in the private driver provider; provider instances are used directly. The
loader sets `FIREBIRD` to an external provider's root before loading its client library when
the variable is unset or resolves to another directory. It leaves an equivalent existing
path unchanged. The private driver provider has no root metadata until after loading, so
this automatic setup applies only to supplied providers. `APIHook.LOADED` callbacks initialize
the private provider after the master and utility interfaces are available.

Changes to C layouts, pointer types, or signatures can affect every higher-level wrapper.
Compare them with the supported Firebird client API and run focused integration tests on
the affected Firebird versions. Preserve the initialization order used by `interfaces.py`
and `core.py` hooks.

Variadic C functions must be called as variadic: keep `argtypes` to the fixed parameters and
pass the rest after them, wrapped in their ctypes types, so ctypes passes them as variadic.
`isc_event_block()` is one. Declaring its event names as extra fixed `argtypes` works on
x86-64, where both kinds are passed the same way, but on macOS arm64 variadic arguments go on
the stack, and the names arrived as garbage or crashed the process.
Keep the last fixed argument at least `int` wide: Apple's system libffi (used by Homebrew's
Python) fails `ffi_prep_cif_var()` when it is narrower, so `isc_event_block()`'s `ISC_USHORT`
count is declared `c_int`. `tests/test_events.py::test_event_block_names` checks the buffer it
builds.
