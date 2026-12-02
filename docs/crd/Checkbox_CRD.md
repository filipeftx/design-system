---
id: checkbox
name: Checkbox
version: 0.2.0
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: in_progress
  design_specs: complete
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/ZKI2mH6N93FXT1FKspn1Bg/?node-id=75-167
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-02
---

# CRD: Checkbox

---

# 1 · Requirements

## Purpose

A single yes/no control for picking options in a form, confirming before submitting, or
selecting rows in tables and lists. Each checkbox is independent of the others.

## Scope

**In scope:** independent choices in forms, a lone confirmation such as accepting terms, row
selection, and a select-all parent showing a mixed value.

**Out of scope:**

* A setting that takes effect immediately: Switch.
* Choosing exactly one of several options: Radio.
* A pressed or not-pressed control in a toolbar: Toggle button.

## Anatomy

* **Box**: the square that shows the value.
* **Indicator**: the tick when checked, the dash when mixed. Inside the Box.
* **Label**: the text naming the choice. Optional.

## Functional requirements

* F1: The value is one of unchecked, checked or mixed.
* F2: Mixed is set only by the consumer; no interaction produces it.
* F3: Activating an unchecked checkbox makes it checked.
* F4: Activating a checked checkbox makes it unchecked.
* F5: Activating a mixed checkbox makes it checked.
* F6: The Indicator shows a tick when checked, a dash when mixed, and nothing when unchecked.
* F7: The Indicator icon is fixed per value; the consumer can't replace it.
* F8: There is one size.
* F9: A Label that doesn't fit wraps onto further lines; it is never truncated.
* F10: With a wrapping Label, the Box stays level with the Label's first line.
* F11: The Label can be hidden; the Box's target size is unchanged when it is.
* F12: Checkbox displays the value the consumer gives it; it doesn't compute mixed from other
  checkboxes.

## States

* S1: Default, hover, pressed, focus and disabled apply to every value.
* S2: Error applies to every value, in every state except disabled.
* S3: A disabled checkbox can't be activated and keeps its value.
* S4: Error changes only the Box's appearance; Checkbox renders no error message.

## Behaviour

* B1: A click or tap on the Box or the Label activates the checkbox.
* B2: A click on a link inside the Label opens the link and leaves the value unchanged.
* B3: On check, the Box fill and the Indicator fade in; on uncheck, they fade out.
* B4: Under reduced motion, the Box shows the new value at once, with no fade.
* B5: A change to or from mixed shows at once, with no fade.

## Content

None: Checkbox owns no copy. The Label is the consumer's.

## Accessibility

* A1: Mixed is exposed as `aria-checked="mixed"`, announced as mixed or partially checked.
* A2: Error is exposed as invalid on the checkbox.
* A3: The Indicator is decorative and excluded from the accessibility tree.
* A4: With the Label hidden, the consumer must supply an accessible name; the build fails
  without one.

## Integration

**Composition rules:**

* I1: Content inside the Label, such as a link, is the consumer's; Checkbox doesn't render or
  style it.
* I2: The error message, and its link to the checkbox, come from the consumer.

**Children:** none. The Indicator is an icon, not a component.

**Used in:** none yet.

## Ruled out

* A second, smaller size: no evidenced need, and it risks dropping below the minimum target.
* A read-only state: show the value as text instead.
* A loading state: a checkbox's value is submitted with its form, so it has nothing to wait for.
* Mixed reachable by clicking: the person can't know what choosing "mixed" would mean.
* Activating a mixed checkbox makes it unchecked: less predictable than checked (ARIA Authoring
  Practices).
* An error message rendered by Checkbox: it would duplicate the job for groups.
* Truncating the Label: a cut-off consent label hides what's being agreed to.
* Checkbox managing its children for select-all: that would make it composite.
* The accent colour for a checked Box: the products this serves show selection in green.
* A new Semantic bold success background for the Box: other components would misuse it for
  selection.
* The concept's off-scale Box size and corner radius: the nearest scale steps read the same.
* A smaller Label text style: smaller than the form text around it, and long consent labels
  get harder to read.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Which component owns a group's legend and error message, and a lone checkbox's error message: a Field message, a Fieldset or both? | Filipe | Before Checkbox is ready for dev | Open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| value | Variant | unchecked | unchecked, checked, mixed | Mixed is set by the consumer only (F2) |
| state | Variant | default | default, hover, pressed, focus, disabled | Hover, pressed and focus are interaction states: show them in Figma, don't build them as a prop |
| error | Variant | false | false, true | Never with disabled (S2) |
| Label | Text | Checkbox label | | |
| Show label | Boolean | true | | Off needs an accessible name (A4) |

## Design decisions

* 2026-12-02: F5, activating mixed gives checked: convergent practice (ARIA Authoring
  Practices, Material, Carbon).
* 2026-12-02: S4 and I2, error look only: keeps the atom small and leaves message wiring to the
  form (atom versus consumer).
* 2026-12-02: F12, the consumer computes mixed: the parent-child logic belongs to the table or
  list (atom versus consumer).
* 2026-12-02: A4, an accessible name is enforced, not advised: as advice, unlabelled row
  checkboxes would ship.
* 2026-12-02: B5, mixed changes don't animate: the change comes from other checkboxes, and
  motion there distracts.
* 2026-12-02: A checked Box is green, from the green ramp in the Component tier: the products
  this serves show selection in green. Shared with future Radio and Switch.
* 2026-12-02: Hover and pressed on an unchecked Box are green too, so hover previews the checked
  colour.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Independent choices, where any number can be picked.
* A lone confirmation before submitting, such as accepting terms.
* Selecting rows in a table or list.

**When not to use:**

* For a setting that applies straight away: use Switch.
* To pick exactly one option: use Radio.
* For a toolbar control: use Toggle button.

**Patterns:**

* Select all: the consumer sets the parent to mixed while only some children are checked (F2,
  F12). Activating it makes it checked (F5); the consumer then checks every child.

**Content:**

* With the Label hidden in a row, the accessible name says which row, such as "Select invoice
  1042" (A4).

## Gotchas
