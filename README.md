`abouts.json` is the HAPI project's master list of production HAPI servers

`abouts-dev.json` is the HAPI project's master list of development HAPI servers

`abouts-test.json` is the HAPI project's list of servers with data for testing clients

These files should be used by clients. These files are also available at https://hapi-server.org/meta/

These files are generated or updated daily by amending the content of the `defaults/` files based on the results of `/about` queries. The code that does this is `abouts.py` in the [server-metadata](https://github.com/hapi-server/server-metadata/) repository.

# Adding a Server

The minimal amount of detail is `x_url` and `id`.

Choose either of these options to add a server:

* Post an [issue with your server URL](https://github.com/hapi-server/servers/issues)

or

* Edit the appropriate file in `defaults/` by adding an object with at least `x_url` and `id`.

# Generation Steps

The same steps apply to the `abouts-dev` and `abouts-test`.

1. For each server in `./defaults/abouts.json`, request its `/about` response.
2. If `/about` succeeds, replace the cached entry in `data/tmp/abouts-cache.json` in full. If a request fails, use the cached response, if any, and record the error.
3. Start with the current defaults, then apply the cached `/about` response, if any. A supplied field replaces the entire default value, even if it is `null`. An omitted field keeps its default value.
4. Use the previous generated record only to detect changes. Write the resulting list to `./abouts.json` (or the corresponding dev or test file) and to the generator's `data/` directory.

## `x_URLWatcher` additions

Many of the default `/about` responses in `defaults/` include `x_URLWatcher`, which indicate [URLWatcher](https://github.com/rweigel/urlwatcher) tests to run.

To disable URLWatcher tests, set `x_URLWatcher` to `null` a the servers `/about` response. Setting it to `null` in the appropriate `defaults/` will also work starting when the last successful `/about` response does not include the field.

The `x_URLWatcher` field is omitted from `abouts.json` if it is not present after merging the defaults and the `/about` response.

The `urlwatcher` generator creates the standard `landing` and `catalog` tests in a separate config file.

## `x_SPASE` additions

If `x_SPASE` is absent after merging, the `abouts` generator adds `UNKNOWN` SPASE person and repository IDs before writing `abouts.json`. Unlike the URLWatcher fallback, these values appear in `abouts.json` itself.

# Legacy Files

Nightly, a process generates the legacy `all.txt` and `all_.txt` files using the `abouts` files.

* `all.txt` - List of production HAPI servers
* `all_.txt` - Additional information about servers
* `dev.txt` - List of HAPI servers under development and not production-ready
