---
version: alpha
name: ViewInspector
description: "A SwiftUI testing library. It has no interface of its own."
---

# ViewInspector design

ViewInspector is a library for unit-testing SwiftUI views. It has no app interface. What people see is the API, the error messages and the guides.

This file takes Apple's [Human Interface Guidelines: Layout](https://developer.apple.com/design/human-interface-guidelines/layout), as revised on 9 September 2026, and settles what it means for a testing library. Read it before changing anything people see. If it and Apple's page disagree, Apple's page wins: fix this file in the same change.

This repository is a fork. Keep this file out of pull requests to the original project.

## What to follow here

- Test views exist to exercise one SwiftUI feature. Don't restyle them to match Apple's guidelines, because that can change what a test covers.
- The app in `.watchOS/` only hosts tests. Leave its interface minimal.
- When you add support for a layout API, such as `safeAreaBar`, `ViewThatFits` or `AnyLayout`, add its row to `readiness.md`.
- Examples in the guides are copied by readers. Write them with text styles, leading and trailing edges, and system containers.

## Layout in tests and examples

| Apple's rule | What it means for a test or a guide |
|---|---|
| Size classes | Set them in the environment in the test. Cover compact and regular when a view reads one |
| Dynamic Type | When a view's own body branches on `dynamicTypeSize`, set it in the environment and check which branch is there |
| `ViewThatFits` | Check that each candidate exists and that they run from largest to smallest. Inspection returns every candidate, not the one SwiftUI picks, so a test can pass while the wrong one shows. Proving the choice takes a rendering test, such as a snapshot |
| Leading and trailing | Examples say `.leading`, never `.left`. Test right-to-left by setting `layoutDirection` |
| Safe areas | Inspect the modifier and its edges. ViewInspector doesn't lay views out, so it can't prove where something lands |
| Glass and scroll edge effects | Test that the modifier is on the control and not on its content |

Say that limit wherever a guide shows a layout test: passing means the view asks for the right thing, not that it looks right.

## If this gets a sample app

One screen: a view on the leading side and its inspected tree on the trailing side, or one above the other in a compact width. Selecting a node marks it in both. Use system controls only, so the sample stays readable as code.
