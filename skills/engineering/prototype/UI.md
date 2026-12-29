# UI prototype

Help the user choose between materially different designs for the same task.
Use enough variants to expose the tradeoff. Match the requested number when specified.
For a layout decision, vary information hierarchy, navigation, or the primary action rather than only color or copy.

## Comparable designs

Keep the task, representative data, and design system consistent so the user can judge the differences.
Prefer the existing page when its navigation, density, and surrounding content affect the decision.
Preserve data fetching, route parameters, and authentication. Use disposable local state or stubs for mutations.

If there is no suitable host, use a clearly marked prototype route following the project's conventions.
Share components where that helps comparison, but allow variants to differ in the structure being evaluated.

## Preview isolation

Only an explicit non-production environment and a valid `?variant=` selection enable the preview and its switcher.
Production, unknown environments, and invalid or absent selections must preserve ordinary behavior.
For a prototype-only route, that means the project's not-found behavior.

Example for an existing page:

```tsx
const previewEnabled = process.env.NODE_ENV === 'development';
const variant = searchParams.get('variant');
if (!previewEnabled || (variant !== 'A' && variant !== 'B' && variant !== 'C')) {
  return <ExistingPage {...data} />;
}
return (
  <>
    {variant === 'A' && <VariantA {...data} />}
    {variant === 'B' && <VariantB {...data} />}
    {variant === 'C' && <VariantC {...data} />}
    <PrototypeSwitcher variants={['A','B','C']} current={variant} />
  </>
);
```

## Comparison and handoff

The user can identify the current variant, switch in either direction, and share or reload the selected URL.
A compact floating bar with a label and previous/next controls is one option.
Keep it visually separate from the design without obscuring content. Keyboard shortcuts must not interfere with editing or other controls.

Inspect the variants and verify the ordinary and production paths, including a valid preview URL in production.
Provide the URL, selection keys, tradeoffs, and any verification limits. Leave the choice open unless the user has selected a design.

Retain requested preview artifacts. If production implementation is authorized, adapt the selected design to production requirements.
Exclude rejected variants, preview routes, and prototype controls from the shipped result.
