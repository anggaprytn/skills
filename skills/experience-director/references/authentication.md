# Authentication surfaces

Read this reference when changing sign-in, registration, password recovery, MFA, or another credential flow. Access and established authentication behavior take precedence over expressive treatment.

## Keep access predictable

- Render the actual form immediately. Do not make fields wait for fonts, images, scenes, or animation to load.
- Do not introduce app-driven autofocus, unsolicited selection, a caret jump, scroll movement, or a mobile keyboard on entry. Preserve intentional browser restoration, assistive-technology focus, and existing focus behavior.
- Keep the form stationary. If an identity animation is valuable, let it happen without moving, covering, or delaying controls. Make reduced motion settle directly into the usable screen.
- Keep keyboard submission, focus order, visible focus, validation, error announcements, password visibility, SSO, MFA, recovery, and redirects working as they already do.

## Preserve browser and security behavior

- Preserve stable field identity, labels, autocomplete semantics, password-manager compatibility, and existing browser autofill behavior.
- Preserve backend rules, rate limits, validation, persistence, and auth policy. Do not change them to support a visual effect.
- Never feed credentials, keystrokes, input length, validity, or typing cadence into artwork, motion, or analytics.
- Reflect real pending, failure, recovery, and success states. Prevent duplicate submissions where the existing flow requires it; do not show staged success or delay successful navigation for an effect.

Verify the form at initial render, after hydration or other startup work, during validation and recovery, and when the viewport changes or the browser restores the page. Inspect source behavior and the rendered result; a screenshot alone cannot prove focus, autofill, or submission behavior.
