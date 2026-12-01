---
name: flutter-responsive-layout
description: Make Flutter screens adapt to phone, tablet and desktop/web - breakpoints, a ResponsiveScaffold (bottom bar / navigation rail / side menu), tables that become card lists on phones, forms as pages or dialogs, stat grids. Use when building the shared layout widgets or making a screen work across screen sizes.
---

# Responsive layout

## Concept

The PHP pages were designed for a desktop browser. Flutter runs them on a 360 px phone
and on a 1440 px monitor, so each screen chooses its layout from the **available
width**, not from the device type.

| Width | Name | Typical device |
|---|---|---|
| < 600 | compact | phone |
| 600–1024 | medium | tablet, small window |
| > 1024 | expanded | desktop, web |

| Element | compact | medium | expanded |
|---|---|---|---|
| Navigation | `NavigationBar` (≤5) or `Drawer` | `NavigationRail` | extended rail / side menu |
| Table (`<table>` in PHP) | list of cards | `DataTable`, key columns | full `DataTable`, sort, paging |
| Form (create/edit) | full-screen page | dialog | dialog or side panel |
| Stat cards | 2 per row | 3 per row | 4–6 per row |

## Steps

1. `shared/layout/breakpoints.dart`:

   ```dart
   enum SizeClass { compact, medium, expanded }
   SizeClass sizeClassOf(BuildContext c) {
     final w = MediaQuery.sizeOf(c).width;
     return w < 600 ? SizeClass.compact : w <= 1024 ? SizeClass.medium : SizeClass.expanded;
   }
   ```

2. `shared/widgets/responsive_scaffold.dart`: takes destinations (label, icon, route)
   and a body, and picks bar, rail or side menu by size class. One per role area.
3. `shared/widgets/app_data_table.dart`: takes column definitions and rows. It
   renders a `DataTable` on medium/expanded and `Card`s on compact (title = first
   column, rest as label: value).
4. `shared/widgets/form_presenter.dart`: `showFormAdaptive(context, form)` opens a
   page on compact and a dialog otherwise.
5. Stat grid: `GridView` with `crossAxisCount` from the size class.
6. Use `LayoutBuilder` / `MediaQuery.sizeOf`. **Never** decide layout with
   `Platform.isAndroid`. Platform checks are only for real platform differences
   (e.g. downloads on web).
7. Desktop/web details: hover states, pressing Enter submits forms, sensible tab order,
   scrollbars visible.

## Done when

- Widget tests render each shared widget at 360×800, 800×1100 and 1440×900 with no
  overflow errors.
