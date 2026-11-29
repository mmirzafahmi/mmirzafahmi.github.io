# mmirzafahmi.github.io

Source for my personal site at <https://mmirzafahmi.github.io/>.

Plain HTML and CSS with no build step. A small inline script handles the
light/dark toggle (it follows the system setting until a visitor picks one) and
the mobile menu; the page still reads fine without JavaScript. GitHub Pages
serves the `main` branch as is (`.nojekyll` turns off Jekyll processing).

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

- `index.html`: all content, plus the theme and menu script
- `style.css`: layout, light and dark themes, print styles
- `favicon.svg`: site icon
