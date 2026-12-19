# ajaxorg/ace

> JavaScript code editor to embed in a web page, for developers of online tools.

## The problem
You need a decent code editor in the browser, with highlighting, shortcuts and large files.

## What it actually does
Highlighting for more than 120 languages, 20 themes, vim and Emacs modes, multiple cursors, code folding, regular-expression search, documents up to about 4 million lines. Integrates with a script tag or requireJS. Linting via workers.

## How it is wired
```mermaid
flowchart TD
  ACE["src/ace.js"] --> ED["src/editor.js"]
  ED --> DOC["document.js et edit_session.js"]
  DOC --> RD["virtual_renderer.js"]
  RD --> TK["tokenizer.js"]
  TK --> MD["src/mode"]
  RD --> WK["worker/worker_client.js"]
```

## Trying it
```bash
node ./static.js
npm install
node ./Makefile.dryice.js
npm run test
```

## Cost and gotchas
Free. The license is detected as "unidentified" by GitHub while the README mentions the BSD license. The build uses the dryice tool; ready-to-use builds are in the ace-builds repository.

## What it is not
Not an IDE: an editing component to embed. No language server included (via a separate `ace-linters`).

## Alternatives
No alternative named in the README (it compares itself to TextMate, Vim and Eclipse).

## For you
Ignore: unless you are building a web application with a code area, it brings you nothing.
