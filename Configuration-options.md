
* `vocabulary`:
  * `marc_code`: The vocabulary code in `$2` subfields
  * `marc_prefix`: A prefix used in `$0` subfields that should be added to the value returned from the ID lookup service.
    * *Example*: If `marc_prefix: (NO-TrBIB)` and the ID service returns `12345`, the resulting `$0` value will be `(NO-TrBIB)12345`.
  * `id_service`: URL to ID lookup service: The variables `{vocabulary}`, `{term}` and `{tag}` (MARC tag)
can be used in the URL.
* `default_env`: The environment to use if no environment is specified using the `-e` flag.
* `env`: list of environments. Options for each environment: 
  * `name`: some name. Use with `default_env` to make the environment the default, or specify `-e {name}` to use the environment when running the program.
  * `api_key`: API key from Ex Libris Developer Network.
  * `api_region`: API region code (`na`, `eu` or `ap`)
  * `sru_url`: URL for the SRU endpoint
* `sentry.dsn`: Specify a DSN if you want to log errors to Sentry.
