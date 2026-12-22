# JSON Workbench

A dependency-free browser utility for formatting, minifying and checking JSON. Processing happens in the page; no data is sent by the app.

## Run and use
Open index.html in a modern browser. Paste JSON into the input and choose Format or Minify. The output appears separately; Clear resets both fields.

## Limits
Parsing and serialization use JavaScript JSON.parse and JSON.stringify. Large numbers can lose precision, duplicate keys are collapsed, and output is not a lossless representation of the original text.

## Manual checks
In Chrome, nested JSON formatted with two spaces and minified to compact output. Invalid JSON showed an error and no output. Editing cleared stale output; Clear reset both fields and focused input.
