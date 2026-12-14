# Les 3 prompts (texte intégral)

Source : https://chatgpt.com/share/6b0d663a-0afc-83ed-9443-ee4f3db755d0

## Prompt 1

I want you to refactor the DOM structure and layout architecture of my existing Webflow website directly in Webflow, using your connected Webflow tools.

This is a FRONT-END STRUCTURAL REFACTORING project, NOT a redesign.

My goal is to transform a template-built website into a clean, semantic, maintainable and consistent structure, while preserving the existing visual appearance and functionality as closely as possible.

CORE PRINCIPLE:

DOM REFACTORING + VISUAL REGRESSION CONSTRAINT.

The DOM and underlying structure should improve.
The rendered front-end must remain visually identical to the existing website.

TARGET ARCHITECTURE:

```
BODY
└── page-wrapper
    ├── header
    │   └── navigation
    ├── main
    │   ├── section
    │   ├── section
    │   ├── section
    │   └── ...
    └── footer
```

Use semantic HTML elements where appropriate:
- header
- nav
- main
- section
- article
- aside
- footer

Use divs only when necessary for layout, grouping, positioning or interactions.

OBJECTIVES:

- Improve the DOM hierarchy.
- Create a clear page-wrapper.
- Separate header, main content and footer correctly.
- Organize page content into logical sections.
- Remove unnecessary or redundant nesting where safe.
- Reduce excessive wrapper nesting.
- Improve class naming consistency where necessary.
- Preserve reusable components and shared structures.
- Improve maintainability and scalability.
- Make the structure easier for future developers to understand and modify.
- Preserve semantic HTML and accessibility best practices.

STRICT VISUAL PRESERVATION:

Do not redesign the website.

Do not change:
- Typography
- Font families
- Font sizes
- Font weights
- Colors
- Backgrounds
- Images
- Image cropping or positioning
- Borders
- Border radius
- Shadows
- Spacing
- Widths or heights
- Grid or flex configurations
- Responsive breakpoints
- Hover states
- Animations
- Interactions
- Content
- CMS data or bindings

Do not replace the current design system or introduce new styling conventions.

Preserve existing classes whenever possible.

Do not delete elements until their dependencies and impact have been checked.

WORKING PROTOCOL:

PHASE 1 — AUDIT ONLY.

Do not make any changes yet.

Inspect the entire website, including:
- All pages
- Shared components
- Header
- Navigation
- Footer
- Main content
- Sections
- Wrappers
- CMS collections and bindings
- Interactions
- Responsive behavior
- Existing class structure
- Nested elements
- Repeated patterns

Identify:
- Structural problems
- Unnecessary nesting
- Incorrect semantic hierarchy
- Missing wrappers
- Redundant wrappers
- Inconsistent structures between pages
- Potentially fragile layouts
- Dependencies that may prevent safe restructuring
- Elements that should be reusable components
- Potential risks to the existing visual rendering

Do not modify, create, delete, rename or move any element during this first phase.

OUTPUT:

Provide a complete audit report.

Then propose a refactoring plan organized into logical steps, specifying:
1. What needs to change.
2. What should remain untouched.
3. Which pages or components are affected.
4. The proposed DOM structure.
5. The potential risks.
6. How you will verify that the visual appearance remains unchanged.

Wait for my approval before making any changes.

## Prompt 2

I approve the structural refactoring plan.

Proceed with the implementation directly in Webflow using your connected tools.

This is a DOM and layout architecture refactoring project. The visual design is not to be modified.

IMPLEMENTATION RULES:

1. Follow the approved audit and plan.
2. Work progressively, one page or one major structural area at a time.
3. Start with the shared global structure and reusable components.
4. Then proceed to the individual pages.
5. Preserve existing classes and styles wherever possible.
6. Reuse existing components rather than recreating them unnecessarily.
7. Do not introduce a new design system.
8. Do not make aesthetic improvements or redesign decisions.
9. Do not publish the website.

GLOBAL STRUCTURE:

Create or reorganize the page structure to follow:

```
BODY
└── page-wrapper
    ├── header
    │   └── navigation
    ├── main
    │   ├── section
    │   ├── section
    │   ├── section
    │   └── ...
    └── footer
```

Use semantic HTML appropriately.

Ensure:
- The header is outside main.
- Main contains the primary page content.
- Main content is organized into meaningful sections.
- The footer is outside main.
- The page-wrapper contains the global page structure.
- No unnecessary nesting is introduced.
- No element is removed without verifying its dependencies.

VISUAL REGRESSION CONSTRAINT:

The website must look exactly like the original.

Preserve all existing:
- CSS values
- Classes
- Typography
- Colors
- Images
- Layouts
- Dimensions
- Spacing
- Positioning
- Responsive behavior
- Animations
- Interactions
- CMS bindings
- Content

The only intended changes are structural and semantic.

If a structural change affects the rendered design, revert or correct that change before continuing.

VALIDATION AFTER EACH STEP:

After each major modification:

- Check the element hierarchy.
- Check the rendered appearance against the original.
- Check desktop layout.
- Check tablet layout.
- Check mobile layout.
- Check all interactions.
- Check navigation.
- Check CMS bindings.
- Check that no content has disappeared.
- Check that no unexpected style changes have occurred.

If you cannot verify a particular aspect, clearly report it instead of claiming it is verified.

If a change is risky, stop before executing it and explain the risk.

Proceed with the refactoring and keep me informed of the changes made at each stage.

## Prompt 3

Now perform a complete post-refactoring quality assurance audit of the website.

The goal is to verify that the DOM refactoring has improved the structural architecture without changing the original front-end design or functionality.

COMPARE THE REFACTORED WEBSITE AGAINST THE ORIGINAL WEBSITE.

STRUCTURAL VALIDATION:

Verify:
- page-wrapper exists and is correctly organized.
- Header is correctly separated from main.
- Navigation is correctly structured.
- Main contains the primary page content.
- Sections are logically organized.
- Footer is outside main.
- Semantic HTML is used appropriately.
- Unnecessary nesting has been reduced where safe.
- No unnecessary wrappers were introduced.
- Reusable components remain consistent.
- Classes remain consistent.
- There are no broken structural dependencies.

VISUAL REGRESSION VALIDATION:

Compare the original and refactored website on all available pages.

Check:
- Desktop
- Tablet
- Mobile

Verify that there are no unintended differences in:
- Typography
- Colors
- Spacing
- Alignment
- Widths
- Heights
- Layout
- Images
- Image crops
- Backgrounds
- Borders
- Shadows
- Navigation
- Responsive behavior
- Animations
- Hover states

FUNCTIONAL VALIDATION:

Verify:
- Navigation links
- Buttons
- Forms
- Dropdowns
- Menus
- Mobile menu
- Interactions
- Animations
- CMS content
- CMS bindings
- Reusable components

Do not publish the website.

If you identify any regression:
1. Identify the exact affected element.
2. Identify the structural change that caused the issue.
3. Correct the issue without redesigning the website.
4. Recheck the affected page and responsive breakpoints.

FINAL REPORT:

Provide a report containing:

1. Overall refactoring status.
2. Pages successfully refactored.
3. Structural improvements made.
4. Components modified.
5. Wrappers added or removed.
6. Classes renamed or modified.
7. Visual regressions identified and corrected.
8. Remaining functional issues.
9. Elements that could not be verified.
10. Any manual checks still required before publishing.

Be transparent about what you actually verified using your available tools.

Do not claim pixel-perfect verification unless you were able to compare the original and refactored rendered versions.
