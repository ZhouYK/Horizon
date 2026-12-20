---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20 23:01:55 +0000
lang: en
report: ai
---

> From 37 items, 1 important content pieces were selected

---

1. [Datasette Lite Becomes an npm Web Component](#item-1) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Datasette Lite Becomes an npm Web Component](https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/) ⭐️ 6.0/10

Simon Willison published a new \`datasette-lite\` npm package \(part of his Datasette Advent calendar, Day 20\) that packages Datasette Lite as a reusable Web Component installable via npm or loadable directly from a CDN such as UNPKG. He also launched a configuration tool at lite.datasette.io/npm/ that generates copy-paste HTML for embedding Datasette Lite with your own data in any web page. Previously, self-hosting Datasette Lite on your own site was an undocumented and convoluted process; now anyone can add an interactive, SQL-queryable dataset viewer to a page with a few lines of HTML and no server. This significantly lowers the barrier to embedding browser-based data exploration into documentation, blogs, and other static sites. The component loads Datasette Lite from UNPKG and still runs entirely client-side via Pyodide \(CPython compiled to WebAssembly\), meaning the user&\#x27;s browser performs all the Python execution and data processing. The configuration tool outputs the HTML snippet for you, which is useful for pointing the component at your own data files.

rss · Simon Willison · Dec 20, 22:50

**Background**: Datasette is an open-source tool by Simon Willison for exploring and publishing data, usually run as a Python web server that serves a SQLite database through a web interface and JSON API. Datasette Lite removes the server entirely: it packages Datasette using Pyodide, a port of CPython to WebAssembly, so the whole application runs inside the browser tab and databases can be loaded from URLs, including files hosted on GitHub. Web Components are a set of native browser APIs for defining custom HTML elements with encapsulated behavior, which is what makes a \`&lt;datasette-lite&gt;\` tag possible.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>
<li><a href="https://pyodide.org/">Pyodide — Version 314.0.8</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements">Using custom elements - Web APIs | MDN</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#Web Components`, `#WebAssembly`, `#Pyodide`, `#npm`

---