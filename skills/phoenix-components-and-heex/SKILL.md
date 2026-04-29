# Phoenix Components and HEEx

## Use this skill when

- The change involves function components, LiveComponents, slots, attrs, HEEx templates, or UI composition.
- You need to choose between inline markup, a function component, or a LiveComponent.
- You are changing component APIs or reusable view structure.

## Do not use this skill when

- The task is mainly about LiveView lifecycle, event flow, or state ownership.
- The change is mostly about routing, controllers, or JSON API behavior.
- The work is only about CSS or frontend assets outside HEEx concerns.

## Workflow

- Define the rendering boundary first and keep the component API explicit.
- Prefer function components for stateless composition and use LiveComponents only when their lifecycle or event boundary is needed.
- Keep attrs, slots, and assigns explicit rather than passing broad maps by habit.
- Preserve local naming, organization, and component conventions already used in the project.
- Keep conditional rendering straightforward and keep markup readable before extracting more abstractions.

## Checklist

- Component inputs are explicit and narrow.
- Slot usage is clear and matches existing project conventions.
- HEEx stays safe and does not bypass escaping without a real reason.
- The component boundary reduces duplication or clarifies intent.
- Lifecycle-heavy logic was not moved into a component unnecessarily.

## Validation

- Compile or render the changed template path so HEEx errors surface immediately.
- Use focused LiveView or component-facing tests when the component API or conditional rendering changed.
- If the component participates in stateful flows, verify the caller still owns the right state.
