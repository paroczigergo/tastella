# Tastella

The website of the Tastella iPhone keyboard: https://paroczigergo.github.io/tastella/

Plain HTML and one style sheet, in English and, under `hu/`, in Hungarian. GitHub Pages serves the `main` branch.
The pictures in `img/` are drawn by the keyboard's own code. The exception is `buymeacoffee.svg`, the cup of Buy Me a Coffee's own button, kept here so that the page loads nothing from other sites. The privacy page has to match what the app does.

Browsers keep the style sheet for ten minutes, so its address carries a version. After changing `style.css`, run:

    v=$(shasum style.css | cut -c1-8); sed -i '' -E "s#(href=\"(\.\./)?style\.css)(\?v=[0-9a-f]*)?\"#\1?v=$v\"#" *.html hu/*.html
