# Navigation shells and settings

Use this reference when designing navigation shells, application chrome, settings workspaces, or collection and editing interactions. Apply only the patterns relevant to the product and task. For detailed rendered checks, also use the [rendered-experience review rubric](visual-review-rubric.md).

## Navigation shells

Treat sidebars, headers, toolbars, navigation rails, content, and contextual panels as one spatial system. Set relational rules for icon geometry, alignment, spacing, hit areas, vertical rhythm, and primary or secondary control placement from the product's actual layout.

Prioritize frequent actions and progressively disclose secondary ones through contextual menus, hover or focus actions, selection-aware controls, and inline editing when they fit the task. Keep them discoverable with keyboard and touch equivalents. Prefer safe undo to confirmation when it protects the same outcome; add shortcuts or command interfaces when repeated work warrants them.

Preserve orientation and useful scroll, selection, focus, and input across navigation and updates. Prefer localized updates to refreshing unaffected content. Place popovers relative to their triggers and available viewport, handling collisions and responsive changes. Keep scroll regions, overflow, and clipping predictable; preserve account or workspace controls when that supports the task. Persist preferences only when doing so helps repeated work. Reusing a landmark, such as a logo area for a sidebar toggle, is appropriate only when the purpose remains discoverable by pointer and keyboard, with an accessible name and usable hit area.

## Collections and search results

Reason about plausible collection volumes from 0 and 1 record through 10, 100, 1,000, and 10,000+ where those sizes fit the expected workload. Use the relevant breakpoints to see when empty-state guidance, search, filtering, compact rows, bounded pagination, virtualization, or bulk actions materially help; do not add every scaling mechanism by default. For dense operational records, prefer compact tables when scanning and comparing rows is central, and use a detail drawer when deeper inspection should preserve collection context.

Make search, filtering, sorting, and selection coherent for the collection and task. Keep active queries, filters, and sort order understandable and easy to change or clear; show result counts that match the actual scope. Make selection counts accurate and distinguish selected visible rows or the current page from all matching results. Make any action that expands selection to unseen results explicit, and keep selection behavior predictable when filters, sorting, or pages change. Keep row and bulk actions discoverable and usable with keyboard and touch.

Preserve useful query, filter, sort, scroll, and selection context when users move from a collection to a detail view and return. Refresh affected records without resetting unrelated context; explain material changes to results or selection. Choose pagination, continuous loading, or virtualization according to the task, dataset scale, and users' need to compare, locate, and return to records. Avoid a collection refresh or layout shift that needlessly interrupts this work.

## Forms and editing

Make required fields, valid input, constraints, save behavior, and unsaved changes understandable at the point of editing. Accept reasonable, unambiguous input variations when domain rules allow them. Validate when the result can help the user, without treating a value that is still being entered as a completed error. Identify each invalid field in text and associate its message with the field; for multiple errors, make the issues easy to find and return to. Preserve entered values and editing context through recoverable failures, and keep focus usable or move it intentionally to the errors.

Distinguish invalid input from permission, connectivity, and system failures so the user is not asked to fix an error they cannot correct. Choose explicit saving, autosave, inline editing, or another pattern according to consequence, reversibility, and task frequency. Make pending or unsaved changes clear, and follow the system-state guidance in [information necessity and microcopy](information-and-microcopy.md) to distinguish a submitted change from confirmed persistence.

## Settings and operational indicators

Design settings as a task-oriented workspace: group by user goals, add search when scale or discovery warrants it, keep row geometry consistent, and associate labels clearly with controls. Keep common work shallow and reveal infrequent or consequential choices contextually. Support contextual editing, progressive disclosure, and predictable return paths. Avoid fragmenting one task across forms or cards, repeating descriptions, or retaining settings without an established need.

Where users can act on meaningful system state, consider compact indicators for health, resource use, or activity. Base them on verified runtime data, make stale or unavailable values clear, and reveal detail contextually so it does not permanently consume the workspace. Preserve accessible names and non-color cues, and place indicators for the relevant viewports and interaction states.
