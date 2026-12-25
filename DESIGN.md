---
version: alpha
name: ViewInspector
description: "A SwiftUI testing library. It has no interface of its own."
---

# ViewInspector design

ViewInspector is a library for unit-testing SwiftUI views. It has no app interface. What people see is the API, the error messages and the guides.

Layout follows Apple's [Human Interface Guidelines: Layout](https://developer.apple.com/design/human-interface-guidelines/layout), as revised on 9 September 2026. Read this file before changing anything people see. If it and Apple's page disagree, Apple's page wins: fix this file in the same change.

This repository is a fork. Keep this file out of pull requests to the original project.

## What to follow here

- Test views exist to exercise one SwiftUI feature. Don't restyle them to match Apple's guidelines, because that can change what a test covers.
- The app in `.watchOS/` only hosts tests. Leave its interface minimal.
- When you add support for a layout API, such as `safeAreaBar`, `ViewThatFits` or `AnyLayout`, add its row to `readiness.md`.
- Examples in the guides are copied by readers. Write them with text styles, leading and trailing edges, and system containers.

## If this gets a window or a screen

This applies to a sample app or a demo, not to test views.

Follow the Layout page in full. The rules that shape a first version:

- Start from system structures, such as `NavigationSplitView`, `TabView` or a `Form`.
- Put the most important thing at the top, on the leading edge.
- Choose layouts from size classes and available space, never from the device model or orientation.
- Stay inside the safe areas. Only backgrounds run past them.
- Use text styles so text follows Dynamic Type, and let rows stack as it grows.
- Set controls apart from content with Liquid Glass and scroll edge effects, not solid bars.
- On the Mac, keep controls and critical information away from the bottom of the window.

Then replace this section with the real design: colors, type, spacing, components and known gaps.
