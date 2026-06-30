# cocogiri.github.io

Public website for Cocogiri — hosted on GitHub Pages.

## Structure

```
├── index.html              Landing page
├── css/style.css           Shared stylesheet
├── host/
│   ├── index.html          Cocogiri Host (macOS) marketing
│   ├── support.html        Support / FAQ
│   ├── privacy.html        Privacy Policy
│   └── terms.html          Terms and Conditions
├── remote/
│   ├── index.html          Cocogiri Remote (iOS/watchOS) marketing
│   ├── support.html        Support / FAQ
│   ├── privacy.html        Privacy Policy
│   └── terms.html          Terms and Conditions
└── .nojekyll               Disables Jekyll (plain static HTML)
```

## URLs

| Page | URL |
|---|---|
| Landing | https://cocogiri.github.io |
| Host marketing | https://cocogiri.github.io/host |
| Host support | https://cocogiri.github.io/host/support |
| Host privacy | https://cocogiri.github.io/host/privacy |
| Host terms | https://cocogiri.github.io/host/terms |
| Remote marketing | https://cocogiri.github.io/remote |
| Remote support | https://cocogiri.github.io/remote/support |
| Remote privacy | https://cocogiri.github.io/remote/privacy |
| Remote terms | https://cocogiri.github.io/remote/terms |

## Local development

Open any HTML file in a browser, or serve locally:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.
