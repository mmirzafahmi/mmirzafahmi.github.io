# mmirzafahmi.github.io

Source for my personal site at <https://mmirzafahmi.github.io/>.

Plain HTML and CSS with no build step. A small inline script counts the
headline numbers up when they scroll into view; the page reads fine without
JavaScript, and all motion stops for visitors who prefer reduced motion.
GitHub Pages serves the `main` branch as is (`.nojekyll` turns off Jekyll
processing).

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

- `index.html`: all content and layout, plus the count-up script
- `style.css`: animations, hover and focus states, and the phone layout
- `assets/mirza.jpg`: portrait
- `assets/logos/`: one-colour tool logos for the stack strip
- `favicon.svg`: site icon
