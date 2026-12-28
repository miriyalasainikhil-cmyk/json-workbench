# JSON Workbench

A small, dependency-free browser tool for validating, formatting and compacting JSON.

## Run

Open `index.html` in a modern browser. No build step or server is required.

Paste JSON into the input, then choose Validate, Format or Compact. Copy copies the current input when the browser permits clipboard access; otherwise it selects the text so you can copy it manually. Clear empties the input.

## Privacy

Processing happens in your browser. The page makes no network requests and does not store the input.

## Limitations

Formatting uses JavaScript's JSON parser and serializer. Duplicate object keys may be collapsed, and large or high-precision numbers can be rounded or changed. Keep a backup of the original input if exact numeric representation matters. Invalid JSON is left unchanged.

## Manual checks

Validate a valid object; format it and compact it again. Try malformed JSON and confirm an error appears without changing the input. Check Copy and Clear in your browser.