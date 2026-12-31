# Design system change list

Gaps found on the portfolio site with `@pikonen/second-design-system` 0.2.0, in
priority order. The site is now on 0.5.0. Component changes start in Figma. Proposed prop and component
names are suggestions.

## 1. Move Code Connect out of runtime dependencies (done in 0.2.1)

`@figma/code-connect` is now under `devDependencies`, so consuming apps no longer
install it.

## 2. Links that look like buttons or text links (done in 0.4.0)

`Button` renders `<a>` when given `href`, and there is a new `Link` component
(default, muted, underlined). Figma has no text link component yet; add one to
match.

## 3. Error state on Input and Textarea (done in 0.3.0)

Both take an `error` prop, and the site uses it. The Figma file shows the error
style for `Input` only; add the same variant to `Textarea`.

## 4. Icons (social icons done in 0.5.0)

- **Done:** LinkedIn, Instagram and WhatsApp come from the package.
- **Now:** search and close are still inline SVGs in `UiIcons.tsx`.
- **Change:** publish those two as well.
- **Done when:** `UiIcons.tsx` is removed.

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
