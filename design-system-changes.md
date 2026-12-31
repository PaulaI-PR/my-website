# Design system change list

Gaps found on the portfolio site with `@pikonen/second-design-system` 0.2.0, in
priority order. Component changes start in Figma. Proposed prop and component
names are suggestions.

## 1. Move Code Connect out of runtime dependencies

- **Now:** `@figma/code-connect` is listed under `dependencies`, so every
  consuming app installs it. `npm audit` flags its chain (`glob`, `jsdom`,
  `parse5`).
- **Change:** move it to `devDependencies` and release 0.2.1.
- **Done when:** installing the package adds no Figma tooling.

## 2. Links that look like buttons or text links

- **Now:** `Button` always renders `<button>`, including `variant="link"`.
  Contact puts `ds-button` classes on `<a>` elements for the social links.
  "Back to search", "View case", phone and email are hand-styled links.
- **Change:** let `Button` render `<a>` when given `href`, and add a text link
  style or `Link` component (default, muted and underlined).
- **Done when:** the site uses no `ds-button` class names and no hand-styled
  text links.

## 3. Error state on Input and Textarea

- **Now:** the site passes the message as `helperText`, sets `aria-invalid` and
  recolours it with a `.field-error` override of internal class names.
- **Change:** add an `error` prop that shows the message, styles the field and
  sets `aria-invalid`.
- **Done when:** `.field-error` is removed from `src/styles.css`.

## 4. Icons

- **Now:** search, close, Instagram, LinkedIn and WhatsApp are inline SVGs in
  `UiIcons.tsx` and `SocialIcons.tsx`.
- **Change:** publish these as an icon set.
- **Done when:** both files are removed.

## 5. Dialog

- **Now:** the search popup is a custom `<dialog>` in `SearchDialog.tsx`.
- **Change:** add a `Dialog` with title, close button, backdrop and focus
  handling.
- **Done when:** the site supplies only the dialog content.

## 6. Missing text styles

- **Now:** `text-body` (14/24), `text-body-medium` (14/24, medium) and
  `text-subtle` (14/20) are defined in `src/styles.css`.
- **Change:** check Figma. If these are defined styles, export them. If not,
  move the site to existing styles.
- **Done when:** the site defines no text styles of its own.

## 7. Radio group

- **Now:** Login builds the group from a `<fieldset>` and a hand-styled
  `<legend>`.
- **Change:** add a `RadioGroup` with a label.
- **Done when:** the site styles no legend.

## 8. Navigation content width

- **Now:** the site overrides `.ds-nav` and `.ds-nav__wrapper` to align the
  navigation with the 960px page column.
- **Change:** add a width option or a token for the content width.
- **Done when:** the override is removed from `src/styles.css`.

## After each release

Upgrade the site, update `src/second-design-system.d.ts`, run
`npm run build:ds-theme` if tokens changed, and remove the matching workaround.
