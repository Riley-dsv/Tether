# Accessibility invariants

This document is a normative architecture and product contract for Tether.
Changes to navigation, content, interaction, authentication, notifications,
platform integration, or application state must preserve these rules. This is
not a collection of optional tips.

The words **must**, **must not**, **required**, and **cannot** describe
requirements. **Should** is used only when a requirement may have a documented
platform limitation or a user need that conflicts with another user need.

## Standards baseline

- Tether must meet [WCAG 2.2](https://www.w3.org/TR/WCAG22/) Level AA for all
  applicable content and interactions. Native mobile requirements must be
  interpreted using
  [WCAG2ICT](https://www.w3.org/TR/wcag2ict-22/) rather than dismissed because
  Tether is not a website.
- Product conception must incorporate the objectives and design patterns in
  [Making Content Usable for People with Cognitive and Learning Disabilities](https://www.w3.org/TR/coga-usable/)
  (COGA). WCAG conformance alone is not sufficient for Tether's audience.
- Android builds must expose and consume accessibility information through the
  Android accessibility framework. Platforms that use AT-SPI must expose an
  equivalent usable accessibility tree through AT-SPI.
- A platform bridge is an interoperability mechanism, not proof of
  accessibility. Flutter semantics, Android Accessibility, and AT-SPI output
  must be tested with the assistive technologies that consume them.

These standards are a floor. When two requirements differ, Tether must satisfy
the stronger requirement unless doing so creates a demonstrated conflict for
another accessibility need. Such conflicts must be documented and tested with
affected users.

## Equivalent access

- Every feature available by touch must remain operable with assistive
  technology, keyboard or switch input where the platform supports it, and
  without time-sensitive gestures.
- Accessibility must not create a reduced-authority or reduced-privacy mode.
  A person using assistive technology must be able to create, read, edit,
  acknowledge, transfer, and manage the same authorized content.
- Meaning, state, status, importance, authorship, recipients, and visibility
  must not be communicated by color, position, shape, sound, or animation
  alone.
- Unknown and collective attribution must remain distinguishable from named
  members without relying only on an avatar or color.
- Accessibility preferences must belong to the workspace or device experience,
  not to an identity that the user must authenticate as before the preference
  can take effect.

## Cognitive accessibility and conception

- Screens must have a clear purpose, a stable title, and a predictable primary
  action. Controls performing the same action must use consistent names,
  placement, and behavior.
- The interface must use familiar controls and plain, concrete language.
  Unexplained icons, ambiguous labels, and novel gestures must not be the only
  way to perform an action.
- Critical paths must contain only necessary steps. Optional configuration must
  not interrupt sending a message, reading a handover, completing a task, or
  unlocking a profile.
- Users must not be required to remember information from another screen when
  it can be retained, repeated, selected, or reviewed in context.
- A multi-step operation must identify the current step, what remains, and how
  to cancel or return without losing unrelated work.
- Destructive, privacy-sensitive, or externally visible actions must clearly
  state their effect before confirmation. Completion, failure, and pending
  states must provide immediate, understandable feedback.
- Errors must identify what happened and how to recover without blaming the
  user. Entered content must be retained when recovery does not make retaining
  it unsafe.
- Information density must remain manageable. Secondary actions may be
  progressively disclosed, but they must remain discoverable and their
  location must be consistent.
- Tether must not introduce flashing, forced motion, surprise audio, or
  unnecessary interruptions. Motion and repeated reminders must respect system
  preferences and user-controlled reduction settings.
- Design validation must include people with cognitive and learning
  disabilities. Automated WCAG checks cannot substitute for this evaluation.

## Semantics and accessible names

- Every interactive element must expose a non-empty, localized accessible name,
  its role, current state, value where applicable, and available actions.
- Accessible names must describe purpose rather than appearance or location.
  Visible labels and programmatic names must agree.
- Decorative content must be excluded from the accessibility tree. Meaningful
  images and icons must expose an equivalent text alternative.
- Custom widgets must provide semantics equivalent to the native control they
  replace. A painted or gesture-only widget without an accessible semantic
  representation is prohibited.
- Headings, groups, lists, dialogs, live status, text fields, and selectable or
  expanded states must be represented structurally, not simulated with visual
  styling.
- Combined semantics must not hide distinct actions. Split semantics must not
  produce duplicated, misleading, or excessively noisy announcements.
- Sensitive values such as PINs must use protected-field semantics and must not
  be announced, copied into labels, logs, or accessibility events as plaintext.

## Focus, navigation, and input

- Focus order must follow the visual and logical reading order. It must not
  depend on database identifiers, build order accidents, or animation timing.
- Opening a route, dialog, menu, or error must move focus to an appropriate
  starting point. Closing it must restore focus to the control or context that
  opened it when that control still exists.
- Focus must never become trapped, disappear behind an overlay, or move to
  background content while a modal surface is active.
- Dynamic updates must not unexpectedly steal focus. Important asynchronous
  changes must be announced without repeatedly interrupting current speech.
- All actions must be available without multi-pointer or path-based gestures.
  When drag, swipe, long-press, or device motion is supported, an accessible
  single-pointer alternative must exist.
- Touch targets must satisfy WCAG 2.2 target-size requirements and Android
  accessibility guidance. Spacing must prevent adjacent destructive actions
  from being activated accidentally.
- Orientation, text input method, hardware keyboard use, and switch access must
  not remove functionality unless a specific orientation is essential to the
  operation.
- Time limits must be avoided. Security timeouts may remain, but the user must
  receive an accessible warning and a safe way to continue when extending the
  session would not weaken the security invariant.

## Visual and responsive presentation

- Text and meaningful non-text content must meet WCAG 2.2 AA contrast
  requirements in every supported theme and state, including disabled, focused,
  selected, error, and pressed states.
- The app must honor platform text scaling. Content and controls must remain
  readable and operable without clipping, overlap, loss, or horizontal
  scrolling for ordinary text at the WCAG reflow and text-spacing baselines.
- Layout must adapt to narrow screens, large text, display zoom, and changes in
  orientation. A fixed pixel layout must not be required to understand reading
  order or relationships.
- Focus indicators must be visible, have sufficient contrast, and must not be
  obscured by sticky bars, dialogs, keyboards, or scrolling containers.
- Content must remain understandable when animation is disabled, images do not
  load, or color perception differs.

## Android Accessibility interoperability

- Flutter widgets and platform views must expose one coherent Android
  accessibility node tree with correct bounds, traversal order, class or role,
  actions, labels, states, and collection information.
- TalkBack and Voice Access users must be able to discover, understand, and
  activate every action. Switch Access must be able to reach actions without
  scanning hidden or inactive controls.
- Route changes, dialogs, validation failures, progress, and completed actions
  must generate appropriate accessibility events; repeated rebuilds must not
  cause announcement storms.
- Android font size, display size, bold text, contrast, animation, and
  accessibility timeout preferences must be honored where exposed by the
  platform.
- The Android accessibility tree must not expose protected content that the
  active session is not authorized to render. Locking or switching members must
  remove stale protected nodes and announcements as well as visible widgets.
- Release verification must include manual TalkBack traversal and activation,
  keyboard navigation, Voice Access, and Switch Access on a supported Android
  version, plus Android's automated accessibility checks.

## AT-SPI interoperability

- On platforms whose Flutter embedding supports AT-SPI, every actionable or
  meaningful semantic node must be represented with the corresponding role,
  name, description, state, value, relation, action, and text interfaces.
- AT-SPI focus and selection must remain synchronized with application focus
  and selection. Hidden, inactive, or unauthorized content must not remain in
  the accessible object tree.
- Text controls must expose caret, selection, editable state, and text changes
  without exposing protected values.
- Dynamic content must emit bounded, meaningful AT-SPI events. Rebuilds must
  not destroy and recreate the entire accessible tree when the logical objects
  remain unchanged.
- Desktop release verification must include tree inspection and operation with
  an AT-SPI consumer such as Orca when that platform is supported for release.
  An unsupported platform must be described as unsupported; it must not be
  claimed accessible solely because Flutter can build for it.

## Privacy and security interaction

- Accessibility services are untrusted external consumers. They receive only
  the content currently authorized for presentation under the
  [security invariants](security-invariants.md).
- Accessibility labels, announcements, autofill metadata, platform events, and
  notification content must not bypass message visibility or session locks.
- Security controls must remain accessible. Accessibility must not be disabled
  on a PIN screen as a substitute for protecting the PIN.
- Authentication failures must be communicated accessibly without announcing
  the attempted PIN or revealing whether an unrelated member credential exists.
- Privacy protections such as `FLAG_SECURE` must not remove the semantic access
  required by the authorized person operating the device.

## Required verification

Accessibility-sensitive changes must retain automated coverage for:

- semantic labels, roles, values, states, and actions;
- logical focus and traversal order, including dialogs and route transitions;
- large text, narrow layouts, text spacing, and supported orientations;
- contrast and non-color communication for every state;
- keyboard and alternative-action operation;
- bounded announcements for live and asynchronous updates;
- removal of protected semantics after lock or identity switch.

Release acceptance additionally requires manual assistive-technology testing
on each supported platform and cognitive-usability evaluation for new or
materially changed critical paths. Test results and known exceptions must be
recorded with the affected standard, screen, severity, owner, and intended
resolution.

Do not weaken or delete an accessibility test solely to accommodate a new
feature. A temporary exception requires a documented barrier, an accessible
alternative where possible, and a tracked remediation. When an invariant
intentionally changes, update this document, the related architecture decision,
and its tests in the same review.
