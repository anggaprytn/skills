# Navigation shells and settings

Use this reference when designing navigation shells, application chrome, or settings workspaces. Apply only the patterns relevant to the product and task. For detailed rendered checks, also use the [rendered-experience review rubric](visual-review-rubric.md).

## Navigation shells

Treat sidebars, headers, toolbars, navigation rails, content, and contextual panels as one spatial system. Set relational rules for icon geometry, alignment, spacing, hit areas, vertical rhythm, and primary or secondary control placement from the product's actual layout.

Prioritize frequent actions and progressively disclose secondary ones through contextual menus, hover or focus actions, selection-aware controls, and inline editing when they fit the task. Keep them discoverable with keyboard and touch equivalents. Prefer safe undo to confirmation when it protects the same outcome; add shortcuts or command interfaces when repeated work warrants them.

Preserve orientation and useful scroll, selection, focus, and input across navigation and updates. Prefer localized updates to refreshing unaffected content. Place popovers relative to their triggers and available viewport, handling collisions and responsive changes. Keep scroll regions, overflow, and clipping predictable; preserve account or workspace controls when that supports the task. Persist preferences only when doing so helps repeated work. Reusing a landmark, such as a logo area for a sidebar toggle, is appropriate only when the purpose remains discoverable by pointer and keyboard, with an accessible name and usable hit area.

## Settings and operational indicators

Design settings as a task-oriented workspace: group by user goals, add search when scale or discovery warrants it, keep row geometry consistent, and associate labels clearly with controls. Support contextual editing, progressive disclosure, and predictable return paths. Avoid fragmenting one task across forms or cards, repeating descriptions, or retaining settings without an established need.

Where users can act on meaningful system state, consider compact indicators for health, resource use, or activity. Base them on verified runtime data, make stale or unavailable values clear, and reveal detail contextually so it does not permanently consume the workspace. Preserve accessible names and non-color cues, and place indicators for the relevant viewports and interaction states.
