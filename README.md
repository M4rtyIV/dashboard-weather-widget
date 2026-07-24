# Nutrient Workflow Weather Widget

A single-file, responsive weather widget designed to be hosted on GitHub Pages and embedded in Nutrient Workflow.

## What it uses

- Plain HTML, CSS, and JavaScript
- National Weather Service API (`api.weather.gov`)
- No API key
- No server-side code
- U.S. locations and U.S. territories only

## Quick setup

1. Create a new public GitHub repository, such as `nutrient-weather-widget`.
2. Upload `index.html` to the root of the repository.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Open the published URL shown by GitHub Pages.
7. Click the gear icon, enter a location label plus latitude and longitude, and click **Copy permanent URL**.

A permanent URL will look like:

```text
https://YOUR-USERNAME.github.io/nutrient-weather-widget/?lat=39.4312&lon=-77.8042&name=Shepherdstown%2C+WV
```

## Embed example

```html
<iframe
  src="https://YOUR-USERNAME.github.io/nutrient-weather-widget/?lat=39.4312&lon=-77.8042&name=Shepherdstown%2C+WV"
  title="Local weather"
  style="width:100%;height:470px;border:0;border-radius:12px;overflow:hidden;"
  loading="lazy">
</iframe>
```

If Nutrient Workflow has an **External URL**, **Web Page**, or equivalent widget, use the permanent URL directly instead of pasting iframe HTML.

## URL parameters

- `lat`: latitude, such as `39.4312`
- `lon`: longitude, such as `-77.8042`
- `name`: displayed location label
- `setup=1`: opens the setup panel automatically

## Notes

- The top temperature is the NWS current-hour forecast, not a station observation.
- The widget refreshes automatically every 30 minutes.
- GitHub Pages is public. Do not place passwords, API keys, or sensitive information in the repository.
- If Nutrient Workflow blocks the page, check its Content Security Policy or external-domain allowlist for `github.io` and `api.weather.gov`.
