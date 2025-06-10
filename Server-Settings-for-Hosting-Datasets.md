In addition to manually dragging and dropping files into the browser window, the Delphy home page has an option to read URLs with `.dphy`, `.fasta`, or `.maple` data directly into the Delphy app. Because of the security issues associated with cross-site connections, it's necessary to add special headers to your server configuration to make files available.

These are the three headers needed:

```
Access-Control-Allow-Origin: https://delphy.fathom.info
Access-Control-Allow-Methods: "*"
Access-Control-Allow-Headers: "*"
```

As long as your server has those headers on the files being sent, they should load properly from the [delphy.fathom.info](https://delphy.fathom.info) home page.

You can read more about these headers and how they work in [Mozilla's CORS documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS).