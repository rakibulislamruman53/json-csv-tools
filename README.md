# JSON and CSV tools that run in your browser

Free converters and formatters for JSON, CSV, YAML, XML and SQL. Everything runs client-side, so your files are never uploaded.

**Site:** https://json2csv.online/

## Tools

| You have | You want | Tool |
|---|---|---|
| JSON or JSON Lines | CSV | [JSON to CSV](https://json2csv.online/) |
| JSON Lines / NDJSON | CSV | [JSONL to CSV](https://json2csv.online/jsonl-to-csv/) |
| CSV | JSON | [CSV to JSON](https://json2csv.online/csv-to-json/) |
| JSON | Excel (.xlsx) | [JSON to Excel](https://json2csv.online/json-to-excel/) |
| JSON | YAML | [JSON to YAML](https://json2csv.online/json-to-yaml/) |
| YAML | JSON | [YAML to JSON](https://json2csv.online/yaml-to-json/) |
| JSON | XML | [JSON to XML](https://json2csv.online/json-to-xml/) |
| XML | JSON | [XML to JSON](https://json2csv.online/xml-to-json/) |
| JSON array | SQL INSERT / CREATE TABLE | [JSON to SQL](https://json2csv.online/json-to-sql/) |
| Two JSON files | List of differences | [JSON Diff](https://json2csv.online/json-diff/) |
| Sample JSON | JSON Schema | [Schema generator and validator](https://json2csv.online/json-schema-generator/) |
| Messy JSON | Formatted / minified JSON | [JSON formatter](https://json2csv.online/json-formatter/) |

## Guides

Practical write-ups for the problems these tools solve.

**Converting**
- [JSON to CSV in Python (pandas and csv)](https://json2csv.online/json-to-csv-python/)
- [JSON to CSV with jq](https://json2csv.online/jq-json-to-csv/)
- [JSON to CSV in JavaScript and Node.js](https://json2csv.online/json-to-csv-javascript-node/)
- [Flatten nested JSON into CSV](https://json2csv.online/flatten-nested-json-to-csv/)
- [Import JSON into Excel with Power Query](https://json2csv.online/import-json-into-excel-power-query/)
- [Excel or CSV to JSON](https://json2csv.online/csv-to-json-in-excel/)
- [Import JSON into MySQL or PostgreSQL](https://json2csv.online/import-json-into-mysql-postgres/)

**Formats and gotchas**
- [JSON vs CSV](https://json2csv.online/json-vs-csv/)
- [JSONL vs JSON](https://json2csv.online/jsonl-vs-json-ndjson/)
- [YAML gotchas: the Norway problem](https://json2csv.online/yaml-gotchas-norway-problem/)
- [XML to JSON: attributes, arrays and text](https://json2csv.online/xml-to-json-attributes-arrays/)
- [JSON Schema basics](https://json2csv.online/json-schema-basics/)

**Fixing problems**
- [Invalid JSON: the 10 most common errors](https://json2csv.online/invalid-json-common-errors-fix/)
- [Unexpected token in JSON](https://json2csv.online/unexpected-token-in-json-fix/)
- [Excel changes long numbers and leading zeros](https://json2csv.online/excel-csv-long-numbers-leading-zeros/)
- [CSV garbled or in one column](https://json2csv.online/csv-garbled-characters-semicolon-excel/)
- [How to open a JSON file](https://json2csv.online/how-to-open-a-json-file/)
- [Compare two JSON files](https://json2csv.online/compare-two-json-files-differences/)

## Why browser-only

Many online converters upload your file to a server. That is a problem for API responses, exports with customer data, or anything under an NDA. These tools parse and convert in your browser, so the data stays on your device.

## Quick reference

**Why numbers look wrong in Excel:** Excel keeps 15 significant digits and drops leading zeros. Import IDs and zip codes as Text, or export to `.xlsx`.

**Why accents are garbled:** save CSV as UTF-8 with a byte order mark.

**Why everything is in one column:** your Excel expects a semicolon separator. Change the delimiter.

## Feedback

Found a file a tool gets wrong? Open an issue with a small sample (remove any private data) and what you expected.
https://dev.to/json2csv/why-excel-breaks-your-json-to-csv-conversions-and-how-to-stop-it-1ie1
