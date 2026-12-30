# AGENTS.md — TailBlade WordPress theme

This file belongs at the root of the active WordPress theme, beside `functions.php`. All relative paths below start there. Read this file before planning work. These instructions also apply to agents working on individual sections, content imports, bug fixes and releases.

## Read this first

**Check for the final marker `END OF TAILBLADE INSTRUCTIONS` on its own line at the end of the document.** Automatic instruction loading may truncate this file. If the end is missing, read the remaining sections directly from the theme's `AGENTS.md` before planning or changing anything. Use bounded reads such as `sed -n '250,450p' AGENTS.md`, continuing through the final line. Do not edit the file to make it fit. If access is unavailable, state which guidance could not be read.

### Essential rules for every task

- Discuss first. Investigate read-only. Before making any change, say **«Прошу разрешения на внесения поправок.»** and wait for approval of the scope. Preserve the owner's work and speak Russian unless asked otherwise.
- Follow the existing starter. Use WordPress and ACF for editable content, BladeOne for server rendering and **Tailwind utilities in Blade for ordinary component styling**. Keep custom CSS for justified exceptions. Do not introduce a second router, CSS architecture or competing data source.
- Keep the path from editor to UI predictable. A row in `flex` with layout `f_team` renders `views/partials/flex/f_team.blade.php` through the dispatcher. Pass `$data`, then `$list` and `$item`. Use `data-team="wrap"` for behavior. Register `FlexTeam.ts` in the existing `FlexContent.ts` when needed.
- Protect existing ACF field keys and compare full groups before sync. Match templates, Barba namespaces and page controllers. Mount per container, dispose on leave and keep persistent code single-instance.
- Keep the first render stable. Render a closed mobile menu, reserve media space, load essential CSS early and keep the LCP element visible. Preserve accessible navigation, consent and route-specific SEO metadata.
- Verify direct requests and transitions, production output, editability and affected breakpoints. Back up before approved data changes. Never publish without approval. Report unverified items honestly.

### Find the relevant section

| Task | Sections |
|---|---|
| Start a project or inspect an existing theme | 1–3 |
| Interpret designs, model content or migrate an HTML prototype | 4–5 and 14 |
| Build a page, component or flexible layout | 5–8 |
| Work on menus, GSAP, Barba, forms or cookies | 8–9 |
| Optimize media, fonts, bundles or runtime | 10–11 and 13 |
| Set up Yoast, metadata, sitemaps or indexing | 12 and 14 |
| Diagnose Google PageSpeed or a layout shift | 9–11 and 13 |
| Test, hand off or deploy | 14–15 |

## 1. Working agreement with the owner

- Start in discussion mode. A question, screenshot, bug report, request for help or request to review something authorizes read-only investigation. Explain what you found, suggest the smallest useful change and wait for approval.
- Before creating, editing, moving or deleting files, including when the owner explicitly requests a change, ask **«Прошу разрешения на внесения поправок.»** State the affected files, intended result and any database or deployment impact first. Wait for a clear yes. A yes applies to the proposed scope, including the implementation and its agreed checks. Ask again for a materially different scope.
- Treat changes to WordPress settings, ACF groups, media, content, menus, URLs and production as changes requiring approval too. Approval to work locally does not authorize publishing, pushing, installing plugins or overwriting production data.
- If the owner says “just look”, stop after inspecting. Do not run builds, formatters, generators or commands that write caches or reports during a read-only review. Do not ask to implement a change they have not requested.
- Speak to the owner in Russian unless requested otherwise. Keep updates short. Use English for code identifiers, technical documentation and new comments. Write public copy, admin labels, help text and accessibility labels in the project's actual language. Preserve spelling and diacritics.
- Check `git status --short` and relevant diffs. Respect staged, unstaged and untracked work. Never reset, clean, force-push, mass-format or commit without authorization. Exclude `node_modules/`, `vendor/` and generated output from normal source exploration. Inspect a compiled artifact only for a specific verification.
- Work from the current checkout. Read the README, manifests, active templates and the latest relevant commits. Treat old examples as references. Never paste another client's content, domain, credentials, IDs, contacts or tracking codes into this project.
- Never expose cookies, credentials, private exports or environment values in logs, screenshots or replies. Report precisely what was changed, tested, left untouched and blocked. Distinguish local results from production results.

## 2. Establish the project before coding

Trace one working page from the WordPress template assignment through Blade, ACF, Tailwind, TypeScript, Barba and the production manifest. Check all of the following.

1. Find the active theme, WordPress root, PHP and Node versions, package manager, lockfiles, Composer autoloading, BladeOne configuration and actual template loader. Check how a request reaches `index.php` or the `template_include` filter.
2. Read `package.json`, `vite.config.*`, `tsconfig.json`, lint/format configs, `functions.php`, `includes/setup/`, `views/layouts/default.blade.php`, `src/scripts/main.ts` and `src/styles/app.*`. Determine the installed Tailwind major version and where tokens are defined.
3. Identify the router, page registry, lifecycle hooks, emitter, persistent modules and cleanup conventions. Check if a module already implements the requested behavior.
4. Inspect existing ACF JSON, authorized exports, field names and return formats, page templates, front page, posts page, menus, taxonomies, image sizes, SEO plugin and consent integration. Confirm whether the site is local, staging or live.
5. Inventory supplied design files, fonts, copy, media and prototypes. Build a short page-to-template and section-to-field map. Record uncertain mappings before proposing implementation.

### Which conventions to follow

Use **Gajowa** as the primary reference for Blade composition, Tailwind utilities in markup, short variable names, small partials and module organization. **Strzegom** is a second reference for flexible sections, scope-specific behavior and WordPress integration. **Silekol** provides useful lessons about performance, ACF synchronization, accessibility, SEO and Barba. Avoid copying Silekol's large component stylesheets or its mix of custom component classes and utility styling.

The guide is self-contained. Those repositories are optional. If the owner supplies them, inspect the relevant source files read-only. For a new implementation, use the conventions below. For an existing starter, preserve its working names, paths and APIs. Do not migrate versions or introduce a parallel architecture merely to match an example.

## 3. Directory ownership

Use this as a map. Create a file only when a real feature needs it.

```text
theme/
├── AGENTS.md
├── README.md
├── style.css                         WordPress theme metadata
├── functions.php                     bootstrap, autoload, includes
├── index.php                         template routing and fallback
├── composer.json
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── vite.config.ts
├── acf-json/                         versioned ACF definitions
├── includes/
│   ├── setup/
│   │   ├── env.php                   when provided by the starter
│   │   ├── theme-setup.php           theme support, menus, image sizes, options
│   │   ├── load-blade-templates.php  WordPress to BladeOne bridge
│   │   ├── vite.config.php           dev server and production manifest
│   │   ├── script-modifier.php       narrowly scoped script handling
│   │   └── remove-assets.php         verified unused public assets only
│   ├── helpers/
│   │   ├── utils.php                 small reusable theme helpers
│   │   └── get_webp.php              optional image fallback helpers
│   └── posts/                        existing post queries and registrations
├── views/
│   ├── layouts/default.blade.php
│   ├── home.blade.php
│   ├── flex.blade.php
│   ├── contact.blade.php
│   ├── text.blade.php
│   ├── single.blade.php
│   ├── archive.blade.php
│   ├── 404.blade.php
│   └── partials/
│       ├── layout/
│       │   ├── header.blade.php
│       │   ├── picture.blade.php
│       │   ├── cookies.blade.php
│       │   └── footer/
│       │       ├── footer.blade.php
│       │       └── menu.blade.php
│       ├── ui/                       link, button, burger, tabs, accordion
│       ├── flex/
│       │   ├── content.blade.php     flexible content dispatcher
│       │   ├── f_banner.blade.php
│       │   ├── f_image_text.blade.php
│       │   ├── f_team.blade.php
│       │   └── f_team/               list, slider, item partials as needed
│       └── contact/                  page-specific info, map, form, FAQ
├── src/
│   ├── fonts/                        licensed local web fonts
│   ├── img/                          theme-owned graphics
│   ├── scripts/
│   │   ├── main.ts
│   │   ├── core/                     Page, Emitter, utils, starter infrastructure
│   │   ├── app/                      AppRouter and AppContext when present
│   │   ├── pages/                    Homepage, Flex, Contact, Text, Posts, Error
│   │   ├── modules/
│   │   │   ├── layout/               Header, Footer, shared layout behavior
│   │   │   ├── ui/                   Burger, Accordion, Tabs, Popup
│   │   │   ├── flex/                 FlexContent, FlexBanner, FlexTeam
│   │   │   └── Cookies.ts
│   │   └── types/                    core.types.ts, modules.types.ts, declarations/
│   └── styles/
│       ├── app.css                   Tailwind v4 entry and design tokens
│       └── css/                      _fonts.css, _wysiwyg.css, integration styles
├── tools/                            optional, approved one-off local utilities
├── cache/                            generated BladeOne output
└── dist/                             generated Vite output including .vite/manifest.json
```

- Older starters may have `inc/`, `core/App.ts` + `core/AppState.ts`, `templates/Posts.ts`, `modules/Flex/`, `app.scss` + `scss/` or a single footer partial. Follow the actual variant. Paths are case-sensitive on most production hosts.
- Keep PHP bootstrapping in `functions.php`. Keep registrations and hooks in setup files. Use the existing helper prefix or a short project-specific prefix. Avoid business logic, database writes and repeated queries in partials.
- `style.css` identifies the theme. The visual entry point is under `src/styles/`. Never edit compiled bundles, Blade cache files, WordPress core or third-party packages as a source fix.
- Design exports, raw photos, database backups and reference HTML are working materials. Keep private assets outside the public web root. Exclude secrets, dumps, caches, development reports and temporary packages from release artifacts.

## 4. Design and content model

Before creating ACF definitions, map each screen to an existing content type and template. Use the fewest templates that express the design accurately.

| Design need | WordPress source | Theme implementation |
|---|---|---|
| Unique homepage | Static front page with the assigned Homepage template | `home.blade.php` and `Homepage.ts` |
| Multiple editorial pages with the same building blocks | Pages with Flexible Content | `flex.blade.php` and `Flex.ts` |
| Repeated section or variant | One named ACF layout, optional limited variant field | `partials/flex/f_*.blade.php` |
| Privacy policy or standard article-like page | Title and native editor content | `text.blade.php` and `Text.ts` |
| Contact page | Dedicated fields, shared contact data and map | `contact.blade.php` and `Contact.ts` |
| Reusable collection and details | Posts, terms, thumbnails, excerpts and native content | Query, card partial, `single.blade.php` and `Posts.ts` |
| Header and footer navigation | Registered menu locations and WordPress menus | Layout partials and persistent modules |
| Repeated global content | ACF options or a designated source page | Shared helper and reusable partial |
| Genuine independent content model | Approved custom post type or taxonomy | Register once, define archive and detail routes |

A different screenshot does not automatically require a new template. A post whose design needs only a title, body, excerpt and thumbnail needs no new ACF group. Add an extra detail image or closing callout only when the design requires independent editorial control. Define fallback behavior when it is absent. Keep existing posts working.

Use WordPress permalinks, post/page references, terms and menu locations. Avoid literal domain names, numeric IDs, fixed post counts, array positions used as identities, duplicated category lists and content embedded in scripts. Set ordering explicitly. When a list is automatic, adding a published post to its category must update the list without a theme change. Use a relationship field for intentional manual selection or ordering.

Choose one authoritative source for company details, address, email, phones and social profiles. Reuse it in the header, footer, contact page, CTAs and structured data. Document any deliberate overrides. Hide empty links and optional wrappers. Never invent contact details, certifications, document links, video URLs, analytics IDs or legal copy.

### Design fidelity

- Confirm the actual artboard width, content width, gutters, font metrics and image crops. A filename such as `1920-…` is insufficient. A previous 1440 px artboard with a 1164 px container is an example, never a project default.
- Identify recurring colors, type sizes, weights, spacing, radii, shadows and breakpoints. Discard unused export noise. Compare against the rendered design at its real scale, with fonts loaded and animations settled.
- Match the desktop reference closely. Use supplied mobile/tablet references when available. Otherwise adapt deliberately, keeping the information hierarchy, readable content and usable controls. Avoid scaling an entire desktop layout down.
- Test long Polish words, multiline CTA labels, missing images, uneven card counts, empty lists and editor content longer than the mockup. Let content determine height. Use absolute positioning for decoration and intentionally cropped media inside a sized parent.
- A static HTML redesign is a visual and content reference. Rebuild it with the project's Blade partials, Tailwind tokens and WordPress data. Do not paste the exported page, replace editable sections with static text or import the prototype's CSS wholesale.
- For a content migration compare visible copy, punctuation, headings, links and targets, menu order, phone and email destinations, imagery, alt text, downloads, video IDs and table cells. Flag placeholders, duplicate files, conflicting sources and incomplete copy for review.

## 5. ACF contract

### Naming and ownership

- The Flexible Content field is `flex`. Layout names use `f_` followed by snake_case, for example `f_banner`, `f_image_text` and `f_team`. Each layout name matches one Blade filename exactly.
- Use explicit field prefixes such as `f_banner_title`, `f_banner_content`, `f_banner_image` and `f_banner_mod`. Follow existing suffixes such as `_picture`, `_list`, `_items`, `_position` and `_mod` consistently. Use `contact_*`, `footer_*` or `post_*` for fields owned by those contexts.
- For a new repeater use one convention throughout the section, for example `f_team_list` with `f_team_list_image`, `f_team_list_name` and `f_team_list_text`. Preserve an existing `f_*_items` / `f_*_item_*` convention when extending it.
- Use recognizable labels and concise instructions for the editor. Prefer limited choices like `list` and `slider` over free-form classes or raw CSS. Only show fields that apply to the selected variant.
- Target the correct page template, post type, taxonomy or options page. Read the actual stored template path, for example `views/contact.blade.php`. Add the field group to every template that consumes it and avoid unrelated screens.
- For a new field use an image array when Blade needs named crops, alt text or captions, an attachment ID when a helper consumes it, a link array for URL/title/target, a file ID for managed downloads, a post or term ID for internal references, and a WYSIWYG for actual rich text. Record return formats and honor existing contracts.
- Use editor controls for meaningful content. Use site translations for small fixed interface labels. Icons and decorative assets may live in the theme. Never leave a visible admin field disconnected from its output.

### Example field map for one section

| Field | Type and return value | Consumer |
|---|---|---|
| `flex` | Flexible Content | `partials.flex.content` |
| `f_team` | Layout | `partials.flex.f_team` |
| `f_team_title` | Text | Section heading |
| `f_team_mod` | Select, value `list` or `slider` | Variant choice |
| `f_team_list` | Repeater | Child partial receives `$list` |
| `f_team_list_name` | Text | Person's heading |
| `f_team_list_image` | Image array | WordPress attachment helper |
| `f_team_list_text` | WYSIWYG | Sanitized biography |

### JSON and safe synchronization

1. Read the project's current group JSON and, if available, its current admin export. Compare keys, modification times, locations, subfields, choices, required flags, conditional logic and return formats. Treat discrepancies as a real merge problem.
2. Preserve existing `group_*`, `field_*` and `layout_*` keys. Generate unique keys only for new definitions. Labels can change without renaming stored fields. A field rename or return-format change requires a migration plan.
3. Keep versioned definitions in `acf-json/` when Local JSON is enabled. A field group normally has one JSON object per file. A Tools import may be an array of groups. Check the installed export format. JSON stores the definition. WordPress stores the content separately.
4. Before importing or saving an older admin group, compare it against the newer file. Saving a stale group can silently erase unrelated tabs and fields. After editing, compare the complete recursive set of field keys and layout names. Only approved removals may disappear. Preserve unrelated group settings.
5. If synchronization is pending, explain the direction and back up first. Verify both the edit screen and rendered values, including options, after sync. Never delete field groups to force synchronization. See [ACF Local JSON](https://www.advancedcustomfields.com/resources/local-json/).
6. When importing content, use ACF APIs and field keys for initial writes. Include `acf_fc_layout` in each flexible row. Preserve siblings, existing row order and editor overrides unless the migration explicitly replaces them. Validate raw stored values and formatted values where they differ.

## 6. BladeOne and WordPress rendering

Use the installed BladeOne dialect. Check directives against working templates before assuming Laravel features are available. Keep markup server-rendered so links, headings, main text and media work on direct visits and without JavaScript.

- The shared layout owns the document, `language_attributes()`, charset, viewport, `wp_head()`, `body_class()`, `wp_body_open()`, persistent header, cookie controls, footer and `wp_footer()`. Call each hook once in the appropriate place. Use theme support for `title-tag` and thumbnails. Include a keyboard-accessible skip link and a single main landmark.
- Put one `data-barba="wrapper"` around the changing area and one `data-barba="container"` per rendered page. Keep persistent elements outside the container. Avoid nested main landmarks when the layout already supplies one.
- Page templates compose sections. Shared layout belongs in `partials/layout`, reusable controls in `partials/ui`, flexible sections in `partials/flex` and page-specific fragments in `partials/<page>`. Split a large section into sibling partials such as `f_team/list.blade.php` and `f_team/slider.blade.php`.
- Follow actual WordPress template resolution. A Blade filename alone does not register a template. Confirm template discovery, the saved template slug and front-page settings. In WordPress, the posts index and the static front page can resolve differently. Test the default page, individual posts, archives, search and real HTTP 404 responses. Do not ship blank fallback templates or “Archive page” placeholders. See the [WordPress template hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/).
- Use the existing text domain for translated interface strings. Handle missing plugins and empty fields without warnings. Keep debug tooling local. Preserve title, body, navigation and footer integration with installed plugins.

### Page and dispatcher

A simple assigned template such as `views/flex.blade.php` follows this pattern.

```blade
<?php /* Template Name: Flex */ ?>

@extends('layouts.default')

@section('content')
  <div
    class="main-info"
    data-barba="container"
    data-barba-namespace="flex"
  >
    @include('partials.flex.content')
  </div>
@endsection
```

Use one `views/partials/flex/content.blade.php`. Pass the row explicitly as `$data`. The optional `$id` selects another approved content source. Keep the layout name under ACF control. Check every allowed layout has a matching file before release.

```blade
@php
  $f_sections = function_exists('get_field') ? get_field('flex', $id ?? false) : [];
@endphp

@if (is_array($f_sections))
  @foreach ($f_sections as $section)
    @if (!empty($section['acf_fc_layout']))
      @include('partials.flex.' . $section['acf_fc_layout'], ['data' => $section])
    @endif
  @endforeach
@endif
```

For uncontrolled imported data, validate layout names against the known schema before dispatch. Report missing partials in development. Never construct include paths from HTTP input.

### Variable names and component boundaries

| Variable | Meaning |
|---|---|
| `$f_sections`, `$section` | Flexible rows and the current dispatcher row |
| `$data` | The complete ACF row inside a section |
| `$list`, `$item` | A collection passed to a child and its current member |
| `$image`, `$desktop`, `$mobile`, `$slot` | Image data, art-directed sources and the trusted image fallback |
| `$link`, `$title`, `$target` | Link array in a parent, or individual values expected by the existing UI partial |
| `$mod`, `$position` | Controlled presentation choices |
| `$options` | Global settings passed explicitly to a partial |
| `$loop->index`, `$loop->iteration` | Zero-based index and one-based position |

Use the same names consistently. Avoid relying on variables that leaked from the parent, including `$options`, `$target` and `$mod`. Inspect the partial's inputs. Pass the exact shape it expects. Do not invent a second button or picture API for a new section.

### Worked example — team section

`views/partials/flex/f_team.blade.php`

```blade
@php
  $title = $data['f_team_title'] ?? '';
  $list = $data['f_team_list'] ?? [];
  $mod = $data['f_team_mod'] ?? 'list';
@endphp

@if (is_array($list) && $list)
  <section class="container my-12 lg:my-24">
    @if ($title)
      <h2 class="mb-6 text-2xl font-bold text-main lg:mb-10 lg:text-4xl">
        {{ $title }}
      </h2>
    @endif
    @if ($mod === 'slider' && count($list) > 1)
      @include('partials.flex.f_team.slider', ['list' => $list])
    @else
      @include('partials.flex.f_team.list', ['list' => $list])
    @endif
  </section>
@endif
```

`views/partials/flex/f_team/list.blade.php`

```blade
<ul class="grid gap-x-6 gap-y-10 sm:grid-cols-2 lg:grid-cols-3">
  @foreach ($list as $item)
    <li class="min-w-0">
      @include('partials.flex.f_team.item', ['item' => $item])
    </li>
  @endforeach
</ul>
```

`views/partials/flex/f_team/item.blade.php`

```blade
@php
  $image = $item['f_team_list_image'] ?? null;
  $title = $item['f_team_list_name'] ?? '';
  $text = $item['f_team_list_text'] ?? '';
@endphp

@if (!empty($image['ID']))
  {!! wp_get_attachment_image($image['ID'], 'large', false, [
      'class' => 'aspect-[4/5] w-full rounded-2xl object-cover',
      'sizes' => '(min-width: 1200px) 384px, (min-width: 1024px) 32vw, (min-width: 640px) 48vw, 100vw',
  ]) !!}
@endif
@if ($title)
  <h3 class="mt-4 text-xl font-semibold">{{ $title }}</h3>
@endif
@if ($text)
  <div class="wysiwyg mt-2">{!! wp_kses_post($text) !!}</div>
@endif
```

The heading levels assume a section heading. Require it in ACF or pass the correct level for a titleless variant. Derive `sizes` from actual column widths and gutters. Reuse the item in the slider. Only expose the slider choice once its partial and behavior exist. The slider must remain useful before enhancement.

### Output and loop rules

- Escape plain text with Blade's escaped echo. Output URLs through `esc_url()` and HTML attributes through the correct contextual escaping. Use raw Blade echo only for trusted helper output or appropriately sanitized markup such as `wp_kses_post($text)`. Avoid double escaping.
- Use the WordPress loop and `the_content()` or the existing equivalent for native posts and blocks. Avoid applying content filters twice. Preserve paragraphs, lists, inline links, captions, embeds and tables. Avoid extracting headings or introductions with brittle HTML regexes.
- Use `$loop->iteration % 2 === 0` for the second, fourth and later even items. For alternating layouts prefer responsive order utilities. Keep DOM reading order meaningful. Avoid duplicate mobile and desktop content.
- For optional links, check the URL, choose a meaningful label and default the target safely. Use `rel="noopener"` for new tabs. Honor editor-selected targets. Downloads, external URLs, mail, telephone, map and admin links must bypass Barba when appropriate.
- Use `get_permalink()`, `home_url()`, `get_term_link()` and WordPress media helpers. Check `is_wp_error()` for APIs that return errors. Reset post data after custom loops that change global state. Avoid modifying the main query for a card list.
- Register menu locations, then assign real WordPress menus. Use `wp_nav_menu()` or established menu helpers. No hardcoded arrays of navigation links. Support current links, ancestors, optional subheadings, nested items, missing locations and repeated menus without duplicate HTML IDs.

## 7. Tailwind-first styling

**Build the layout in Blade with Tailwind utilities.** Use the Gajowa convention. The complete responsive layout of an ordinary section should be understandable from its markup.

1. Reuse existing utilities for display, grid, flex, gaps, margins, padding, colors, typography, border radii, shadows, cropping, positioning, states and responsive behavior.
2. Extract repeated design decisions into shared design tokens. Extract repeated markup into Blade partials. Repeating a few simple utilities is acceptable.
3. Use small scoped CSS only for real exceptions. Examples include `@font-face`, rich text from WordPress, generated menu markup, third-party sliders or consent dialogs, complex keyframes and selectors that would obscure the template. Put the exception in the existing narrow stylesheet and import it once.
4. Avoid a page-specific CSS file for every template, hundreds of lines of BEM selectors, large `@apply` blocks, inline presentation styles, duplicate styling systems or utility overrides fighting component CSS. Do not move all markup classes into a global stylesheet for convenience.
5. Keep styling in utilities and behavior in `data-*` hooks. Use `group`, `peer`, `focus-visible:`, `aria-expanded:`, `data-[…]:` and `motion-reduce:` variants supported by the installed version.
6. Write complete literal utility names. Use a finite map or a ternary like `{{ $left ? 'lg:order-first' : 'lg:order-last' }}`. A generated fragment like `bg-{{ $color }}` may disappear in production. Scan Blade, PHP helpers containing utilities and TypeScript. Safelist only known exceptions. See [Tailwind source detection](https://tailwindcss.com/docs/detecting-classes-in-source-files).

### Version-specific setup

**Tailwind v4 starter** — use `src/styles/app.css`, `@import 'tailwindcss'` and the existing Vite plugin. Keep tokens in `@theme`. Add `@source` only for paths the compiler misses. An illustrative setup follows. Replace sample sizes and colors with measured values.

```css
@import 'tailwindcss';
@import './css/_fonts.css';
@import './css/_wysiwyg.css';

@source '../../views';
@source '../scripts';

@theme {
  --font-body: 'Project Sans', sans-serif;
  --color-main: #16446b;
  --color-action: #006a50;
  --text-xl: 1.25rem;
  --text-xl--line-height: 1.35;
  --radius-card: 1rem;
  --spacing-content: 75rem;
}
```

A shared container in this example could use `mx-auto w-full max-w-content px-5`. Padding is inside that maximum width. If the measured content itself is 1200 px, use an outer gutter wrapper and an inner 1200 px maximum, or calculate the outer width accordingly. Prefer the starter's existing `container` convention. Changing `--text-xl` changes every `text-xl` instance. Use a local override when only one heading differs.

**Tailwind v3 starter** — keep `tailwind.config.ts` or `.js`, `theme.extend`, correct `content` globs, the existing `app.scss` and `@tailwind` directives. Include `./views/**/*.blade.php`, relevant PHP paths and `./src/scripts/**/*.ts`. Do not combine v3 and v4 configuration blindly.

### Responsive and interaction rules

- Start mobile-first. Test around every actual breakpoint, especially just below and above the menu switch. Keep CSS and `matchMedia` breakpoints identical. Verify at 320, 375/390, 768, 1024, the design width and a wide desktop when practical.
- Use grids, `min-w-0`, `gap-*` and fluid sizing. Reserve image, video and map space with intrinsic dimensions or an aspect ratio. Avoid global `overflow-x-hidden` as a fix for a broken component.
- Keep one container system. Align heading, media, content, header and footer edges. Account for the admin bar, sticky header, browser chrome and safe areas when relevant.
- Use a real `button` for actions and an `a` for destinations. Provide distinct hover and keyboard focus states. Transition explicit properties, usually over 150–250 ms. Avoid animating layout geometry on hover. Keep touch interactions independent of hover.
- Test contrast for normal and hover states, gradients, disabled states and text over photography. Aim for at least 4.5:1 for ordinary text and 3:1 for large text and meaningful control boundaries. Preserve the approved palette where possible and propose the smallest necessary adjustment.

## 8. TypeScript, page registration and Barba

The entry point imports the project's assets and starts one application. Keep `main.ts` small. Router setup belongs in the existing application class. Persistent UI is initialized once. Page-specific behavior is mounted for each visit and disposed before leaving.

| Blade | Namespace | Controller |
|---|---|---|
| `home.blade.php` | `homepage` | `pages/Homepage.ts` |
| `flex.blade.php` | `flex` | `pages/Flex.ts` |
| `text.blade.php` | `text` | `pages/Text.ts` |
| `contact.blade.php` | `contact` | `pages/Contact.ts` |
| `single.blade.php` | `post` | `pages/Posts.ts` or existing `templates/Posts.ts` |
| `archive.blade.php` | `archive` | `pages/Archive.ts` if needed |
| `404.blade.php` | `error` | `pages/Error.ts` |

These are defaults. Match the actual namespace string, including case. Never reuse `homepage` for an unrelated page. Multiple WordPress pages sharing a template and behavior share a controller. A new marketing page using Flex usually needs only a WordPress page and ACF rows.

### Adding a page type

1. Confirm a unique template is justified. Add its Blade file and one namespace. Assign it in WordPress and verify the actual page template metadata.
2. Add the corresponding controller using the existing `Page` abstraction. A minimal controller is sufficient for a static template.

```ts
import Page from '../core/Page'

const Contact = new Page('contact')

export default Contact
```

3. Import the instance into the existing registry, typically `core/AppState.ts` or `app/AppContext.ts`. Add it once to the array passed to `barba.init({ views: ... })`. Keep the existing `changePage` event contract. Do not initialize Barba twice.
4. Follow the starter's `beforeEnterFunction`, `afterEnterFunction` and `beforeLeaveFunction` hooks where present. Check how `core/Page.ts` invokes them. Some versions take no arguments. If a new feature needs the incoming container, pass it through the existing adapter and its types, or use the existing router hook that already receives it.
5. Handle direct loads, normal transitions, same-namespace transitions, back/forward navigation and rapid consecutive clicks. Verify persistent components update their active state without creating another instance.

### Adding a section with behavior

Only interactive sections need a TypeScript module. Keep passive content in Blade. Place `FlexTeam.ts` in `modules/flex/`. Use `FlexContent.ts` to find all instances in the incoming container and create one module per wrapper. Match the reference pattern `data-team="wrap"`, `data-team="track"`, `data-team="next"`. Query child controls relative to their own wrapper.

Example `views/partials/flex/f_team/slider.blade.php` using a native horizontal list. If the project already uses a shared slider, use that wrapper and its documented cleanup method instead. Do not install another library.

```blade
<div data-team="wrap">
  <ul
    data-team="track"
    class="flex snap-x snap-mandatory gap-6 overflow-x-auto"
  >
    @foreach ($list as $item)
      <li class="w-full shrink-0 snap-start sm:w-[calc(50%_-_0.75rem)]">
        @include('partials.flex.f_team.item', ['item' => $item])
      </li>
    @endforeach
  </ul>
  <div data-team="controls" hidden class="mt-4">
    <button class="min-h-11 px-4" type="button" data-team="prev">
      {{ __('Previous', 'theme-domain') }}
    </button>
    <button class="min-h-11 px-4" type="button" data-team="next">
      {{ __('Next', 'theme-domain') }}
    </button>
  </div>
</div>
```

Replace the sample text domain and use the project's translations. Keep all slides reachable by keyboard. Here is a compact left-to-right example of the module contract.

```ts
class FlexTeam {
  private wrap: HTMLElement
  private events = new AbortController()

  constructor(wrap: HTMLElement) {
    this.wrap = wrap
  }

  init() {
    const track = this.wrap.querySelector<HTMLElement>('[data-team="track"]')
    const controls = this.wrap.querySelector<HTMLElement>('[data-team="controls"]')
    const prev = this.wrap.querySelector<HTMLButtonElement>('[data-team="prev"]')
    const next = this.wrap.querySelector<HTMLButtonElement>('[data-team="next"]')
    if (!track || !controls || !prev || !next) return

    const { signal } = this.events
    const update = () => {
      const end = track.scrollWidth - track.clientWidth
      controls.hidden = end <= 1
      prev.disabled = track.scrollLeft <= 1
      next.disabled = track.scrollLeft >= end - 1
    }
    const move = (direction: number) => {
      const first = track.children[0]
      const second = track.children[1]
      if (!first || !second) return
      const step = second.getBoundingClientRect().left - first.getBoundingClientRect().left
      const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
      track.scrollBy({ left: direction * step, behavior: reduced ? 'instant' : 'smooth' })
    }

    prev.addEventListener('click', () => move(-1), { signal })
    next.addEventListener('click', () => move(1), { signal })
    track.addEventListener('scroll', update, { passive: true, signal })
    window.addEventListener('resize', update, { signal })
    update()
  }

  destroy() {
    this.events.abort()
  }
}

export default FlexTeam
```

Example `modules/flex/FlexContent.ts`. Extend an existing registry in place.

```ts
import FlexTeam from './FlexTeam'

class FlexContent {
  private teams: FlexTeam[] = []

  init(container: HTMLElement) {
    this.destroy()
    container.querySelectorAll<HTMLElement>('[data-team="wrap"]').forEach((wrap) => {
      const team = new FlexTeam(wrap)
      team.init()
      this.teams.push(team)
    })
  }

  destroy() {
    this.teams.forEach((team) => team.destroy())
    this.teams = []
  }
}

export default FlexContent
```

Mount this for every template that can contain `f_team`, including the homepage. For a router that directly receives Barba data, the owner of the view can retain instances by container. The following is the body of an existing integration, not a second router.

```ts
const sections = new WeakMap<HTMLElement, FlexContent>()

function mount(container: HTMLElement) {
  if (sections.has(container)) return
  const flex = new FlexContent()
  flex.init(container)
  sections.set(container, flex)
}

function unmount(container: HTMLElement) {
  sections.get(container)?.destroy()
  sections.delete(container)
}
```

Call `mount(next.container)` when the next page is visible and ready, including first load. Call `unmount(current.container)` before removal. Use a single ownership path. The WeakMap prevents duplicate mounting even when first-load and entry hooks both run. Do not select the first container in the document during a transition. See [Barba lifecycle hooks](https://barba.js.org/docs/advanced/hooks/).

### Routing requirements

- Keep real URLs and functional server-rendered links. Bypass external origins, `mailto:`, `tel:`, file downloads, modified clicks, new windows, WordPress admin/login, editing previews and routes whose scripts require a full reload. Use `data-barba-prevent` where appropriate.
- A menu parent with no destination should be a button. If WordPress emits `href="#"`, handle it as an intentional toggle with `preventDefault()`, keyboard support and Barba exclusion. Preserve real parent links with a separate disclosure button.
- Handle same-page and cross-page fragments. Capture the intended hash before a redirect or Barba response drops it. Retain the fragment in history, resolve the destination inside the incoming container, allow layout to settle and scroll once with the sticky header offset. Support direct hash loads and back/forward without a competing scroll-to-top.
- On actual navigation, close the burger and open submenus, clear stale focus/hover state, update active menu links and ancestors, update the page title and move keyboard focus to the appropriate heading or main landmark. Do not steal focus on initial load. Preserve scroll restoration where applicable.
- Synchronize route-specific head elements from the returned document. Include description, canonical, robots, Open Graph, social cards, relevant alternates and the SEO plugin's JSON-LD. Remove obsolete values and prevent duplicates. Preserve global styles, preloads, persistent scripts, security policies and consent state. Never execute arbitrary response scripts. A full reload is preferable for an incompatible route.
- Update route-dependent body classes deliberately. Keep admin, consent and persistent UI state intact. Load page-specific CSS and modules when a page can first be reached through Barba. Test deep links as well as AJAX transitions.
- Clean up event listeners, emitter subscriptions, timers, animation frames, observers, sliders, maps, requests and tweens. Guard late imports against detached containers. Re-enter a page at least three times and verify a single response per action.
- Use strict TypeScript and narrow types for queried elements, events, imported APIs and hook data. Keep declarations aligned with runtime. Follow the repository's existing imports, quotes, semicolon rules and formatter. Do not suppress errors through broad `any` casts.

## 9. Motion, menus and consent

### Motion

Default to subtle, quick motion. Use CSS for simple hover, focus and press feedback. Use GSAP for coordinated sequences, counters and timelines that benefit from it. Use IntersectionObserver for simple one-time reveals. Import ScrollTrigger only for behavior that requires it.

- Use opacity and transforms. Avoid animating top, width, margins or document height on page load. A user-triggered accordion can animate its own panel. Do not apply a global `transition: all`.
- Keep the main content visible without JavaScript. Never render the full page at opacity zero waiting for a script. Avoid flashing visible content, rewinding it with `gsap.from()` and showing it again.
- Do not delay the LCP image for animation. If the first screen needs a reveal, start it with the first styled frame and keep it short. Skip entrance effects for anchor destinations and already visible content when JavaScript initializes late.
- Reserve stable width for numbers and restore the final text including separators, units and prefixes. Support `prefers-reduced-motion` for GSAP, CSS, counters, autoplay and smooth scrolling.
- Scope animations to the container. Store the GSAP context or media instance, then `revert()` on leave. Disconnect observers separately. Never kill every trigger globally when another module owns some of them.

### Example of a scoped GSAP reveal

Use this pattern only when there is no equivalent shared motion module. Put `data-scroll="box"` on the elements selected for a reveal. Keep initially visible elements in place. Store the returned cleanup function in the page owner and call it on leave. If a preference changes, GSAP reverts the animation state and the observer is disconnected.

```ts
import { gsap } from 'gsap'

export default function mountMotion(container: HTMLElement) {
  const media = gsap.matchMedia()

  media.add('(prefers-reduced-motion: no-preference)', (context) => {
    if (!('IntersectionObserver' in window)) return

    context.add('reveal', (element: HTMLElement) => {
      gsap.from(element, {
        opacity: 0,
        y: 10,
        duration: 0.4,
        ease: 'power2.out'
      })
    })

    const observer = new IntersectionObserver((entries) => {
      if (context.isReverted || !container.isConnected) return
      for (const entry of entries) {
        if (!entry.isIntersecting) continue
        observer.unobserve(entry.target)
        context.reveal(entry.target)
      }
    })

    container.querySelectorAll<HTMLElement>('[data-scroll="box"]').forEach((box) => {
      if (box.getBoundingClientRect().top >= window.innerHeight) observer.observe(box)
    })

    return () => observer.disconnect()
  })

  return () => media.revert()
}
```

Do not animate nested wrappers and their children twice. Do not select elements that own hover transforms or serve as active hash destinations. For a route containing a fragment, skip automatic reveals along the path to the target.

### Prevent the mobile header from shifting the page

The closed menu must occupy zero additional height in the first styled frame, before JavaScript. A full expanded menu that collapses during initialization can move the entire `#content` element. Check the header whenever Lighthouse identifies the content below it as the shifted element.

- Render `data-open="false"` and `aria-expanded="false"` from Blade. Reserve the burger's size and the logo's intrinsic dimensions. Provide a usable no-script alternative.
- Scope collapsed styles to mobile only. For a grid disclosure, use a zero-row closed state and a child with `min-h-0 overflow-hidden`. Hidden links must be unfocusable. Restore normal desktop visibility, scrolling and interactivity on breakpoint changes.
- Keep `aria-controls`, `aria-expanded`, `hidden` or `inert` and the visible state synchronized. Support Escape, outside click, keyboard navigation, focus return and nested submenus. Test parent link and submenu toggle separately.
- Ensure submenus are closed after a Barba transition. Prevent layout changes from scroll locking or late injection of controls. Check the header with throttled JS, with scripts disabled and while signed into WordPress.

### Cookies, forms and maps

- Follow the existing CookieConsent integration. Keep `views/partials/layout/cookies.blade.php`, `src/scripts/modules/Cookies.ts` and `[data-cookies="preferences"]` aligned. Initialize once outside the changing container. Allow preferences to be reopened from every route.
- Preserve approved categories, translations and privacy URLs. Verify that accept, reject, granular choices and withdrawal do what their labels say. Keep optional trackers and embeds behind the applicable consent settings. Do not invent consent text or claim legal compliance.
- Load widget styles together with the widget. If splitting the bundle, keep consent defaults in force before optional scripts. Verify behavior during slow loading, blocked third-party requests and repeated navigation.
- Reinitialize forms, validation and maps safely after navigation. Preserve plugin hooks, nonces and server-side validation. Avoid duplicate submissions. Test form errors locally without sending real customer messages.
- For map embeds accept a validated URL or extract the allowed provider URL from approved iframe markup. Validate protocol and host, then build a titled iframe with safe attributes. Reserve the wrapper height. Use one sizing system, for example `relative min-h-[360px] overflow-hidden` with `absolute inset-0 h-full w-full border-0` on the iframe. Initialize a map only when its container has usable dimensions.

## 10. Assets, typography and responsive media

**Theme graphics** live in `src/img/`. Use descriptive lowercase kebab-case names such as `main-logo.svg`, `main-logo-white.svg`, `arrow-right.svg` and `cookies.svg`. Keep originals supplied by the owner intact. Inspect SVG viewBox, fills, clipping and embedded content. Avoid broadly enabling unsanitized SVG uploads. Decorative icons should be hidden from assistive technology. Icon-only controls need an accessible name.

When the existing `images()` helper resolves a stable filename, ensure Vite emits that file. For a compatible Vite starter a side-effect import may look like `import './../img/main-logo.svg?no-inline'`. Test tree-shaking and actual output. If assets are hashed, use the manifest consistently. Do not mix hardcoded hashed filenames with a stable-name helper.

**Editorial images** belong in the WordPress Media Library and ACF or native featured-image fields. Preserve IDs, captions, alt text and source relationships. Use the existing attachment helper or `wp_get_attachment_image()` for dimensions and responsive sources. Use the existing `partials.layout.picture` contract only if it matches the caller.

```blade
@php
  $image = $data['f_image_text_image'] ?? null;
@endphp

@if (!empty($image['ID']))
  @include('partials.layout.picture', [
      'desktop' => $image['sizes']['large'] ?? ($image['url'] ?? ''),
      'mobile' => $image['sizes']['mobile'] ?? '',
      'slot' => wp_get_attachment_image($image['ID'], 'large', false, [
          'class' => 'block aspect-[4/3] w-full object-cover',
          'sizes' => '(min-width: 1200px) 568px, (min-width: 1024px) 46vw, 100vw',
      ]),
  ])
@endif
```

Check what the picture partial actually emits. A selected `source` overrides the fallback image's `srcset`. Prefer a normal responsive image when only resolution changes. Use `picture` for art direction or alternative formats.

- Register only meaningful image sizes in theme setup. Compare requested width to rendered width multiplied by display density. Provide sensible candidates for mobile, tablet and desktop. Avoid loading separate hidden desktop and mobile images.
- For the primary visible image, use an early HTML image or picture with dimensions, `loading="eager"` and, when it is the likely LCP element, `fetchpriority="high"`. Avoid lazy loading it. Lazy-load below-the-fold media. Keep critical text and links independent of a slider's JS.
- Use WebP or AVIF where supported and smaller at equivalent quality. Retain the original JPEG or PNG fallback. Verify generated sources exist, use correct width descriptors, resolve over HTTPS and match the actual image. When an editor replaces the image, stale variants must not take precedence. Check for empty source URLs before calling a legacy WebP helper. Omit empty source elements.
- Keep decorative images at `alt=""`. Give meaningful images concise contextual alternatives. Avoid repeating a linked heading in the same card. Preserve the media library default unless the design needs a contextual override.
- For an approved batch replacement, map the client's filenames to attachments, verify dimensions, back up originals, thumbnails and metadata, regenerate affected sizes and recheck all references. Never duplicate attachments or change IDs to solve a filename mismatch.
- Prefer licensed self-hosted WOFF2. Verify real weight, style, glyph coverage, language-specific characters, numerals and metrics. Use a single family with correct weights when the assets allow it. Keep the approved visual identity. Use relative CSS URLs Vite can resolve.
- Preload only critical weights actually used above the fold. Use `as="font"`, `type="font/woff2"` and matching `crossorigin`. Ensure the preload URL exactly matches the CSS request in development and production. Check fallback metrics and wrapping when the font arrives. Avoid preloading all weights.

## 11. Vite, builds and runtime

- Use the existing package manager and lockfile. Inspect scripts before running them. Install only missing dependencies within the approved scope. Prefer `pnpm install --frozen-lockfile` for a matching pnpm lock and `composer install` for an existing Composer project. Avoid unrelated upgrades, new lockfiles and package-manager switches.
- Typical development command is `pnpm dev`. Open the **WordPress URL** with the correct local site and Vite running. A standalone Vite preview cannot validate PHP, ACF, permalinks, SEO or consent integration.
- Keep the Vite config and PHP loader in agreement about the theme directory, base URL, development origin, CSS entry, module entry and manifest keys. Inspect the new project's folder name and derive the correct deployment base path.
- In development, load the Vite client and the TypeScript entry as modules. Ensure critical CSS is available at the first render. In production, enqueue the CSS entry and required entry styles in the head through WordPress. Avoid both a JS stylesheet import and a duplicate CSS entry for the same file.
- Avoid asynchronous `preload`-then-`onload` tricks for the entire layout stylesheet. Early unstyled rendering can cause severe layout shifts. Split noncritical integrations only after checking the waterfall. Do not enqueue dynamic widget CSS globally if the module loads it on demand.
- When the compiled entry uses module imports, use a compatible WordPress module loader for the installed version. Keep dependencies in order. Never apply blanket defer/async filters to every plugin or remove WordPress dependencies without checking affected pages, forms and logged-in views.
- Production uses the compiled `dist/` tree and its actual manifest, commonly `dist/.vite/manifest.json`. Ensure hidden directories are copied. Verify every referenced JS, CSS, font, SVG and lazy chunk exists. No production URL should point to localhost, a local development port or a private filesystem path.
- Use `stats.html` from the bundle visualizer when available. Run an approved build and compare raw, gzip and Brotli sizes. Examine large dependencies and duplicate code. It is a local report. Keep it out of deployment. Preserve an existing staged report and do not silently change tracking rules.
- Build only after checking for user edits to generated files. Avoid running whole-project autoformat or fix commands on an unrelated task. Use the project's lint and formatter on changed files. For PHP lint actual PHP files. Render BladeOne templates with the installed compiler because PHP lint alone cannot validate Blade directives.

## 12. SEO and discoverability

SEO is part of the template and content model. Include it in planning and verify it again after publication. Follow [Google Search Essentials](https://developers.google.com/search/docs/essentials) and the installed plugin's actual output.

### Editorial work

- Build an inventory of published, intentionally indexable URLs. Include the front page, unique pages, posts and useful taxonomy or custom archives. Track purpose, primary query, SEO title, description, H1, canonical, social image, schema type, index policy and internal links. Use the actual number of pages in this project.
- Write unique, natural metadata in the site's language based on the real content. A working title range of roughly 45–60 characters and description range of roughly 120–160 can guide editing. These are editorial heuristics. Prioritize intent, clarity and actual search preview width.
- Use accurate brand, place names, services, products and claims. Do not invent superlatives, prices, opening hours, reviews, guarantees or regulations. Avoid keyword stuffing. A Yoast focus keyphrase is an editorial aid. Do not generate a legacy meta keywords tag.
- Use one descriptive visible H1 per page as the project convention. Structure sections with H2 and nested subsections with H3. Choose heading levels by meaning. Style them separately. Avoid duplicate titles from the WordPress editor and hero. Never hide keyword text to improve a score.
- Preserve established URLs. Use meaningful links between overview pages, related posts and conversion pages. If approved URLs change, prepare and verify direct permanent redirects. Avoid chains, orphan pages and misleading anchors.
- Important business content built with ACF must appear in the initial response HTML. An SEO editor's content analysis may miss flexible fields. Verify rendered output before changing content to satisfy a plugin score.

### WordPress and Yoast

1. Confirm which plugin owns titles, descriptions, canonical URLs, robots, XML sitemaps, Open Graph, social cards and schema. Let one integration generate each tag. Do not hardcode a second set in Blade. Keep `wp_head()` intact.
2. Check site name, tagline, front page, permalink settings, language, organization name, verified logo, real social accounts and default sharing image. Respect distinct site and admin languages. Align HTML `lang`, locale and schema with the actual page. Preserve multilingual routing and alternate links.
3. Use page-appropriate schema. Examples include WebPage, AboutPage, ContactPage and CollectionPage. Use article or product markup only when the page genuinely qualifies and data exists. Ordinary service entries stored as posts do not automatically represent news articles. Check the rendered JSON-LD graph for duplicates and contradictory identities.
4. Configure indexability by purpose. Keep useful public content discoverable. Review empty or duplicate category, tag, author, date, attachment and search pages individually. Do not blanket-noindex real landing pages. Keep staging private. Check WordPress search visibility, robots meta and HTTP headers before launch.
5. For a bulk update, inspect the installed Yoast version and supported APIs. Map URLs or slugs to actual IDs. Preserve manual overrides by default. Populate approved titles, descriptions, focus phrases, Open Graph and social fields, image IDs and URLs, and appropriate schema choices. Preserve automatic self-canonicals unless a deliberate alternative is required.
6. Verify plugin output as a logged-out visitor on a direct request, then after a Barba transition. Compare the returned HTML and the current DOM. Ensure one title, relevant description, correct canonical, expected index directive, social metadata, valid schema and a reachable image.
7. Check the preferred HTTPS host, redirection from alternate hosts and HTTP, mixed content, the WordPress Address and Site Address, internal links, media URLs and canonical protocol. If a proxy terminates TLS, verify the host's supported HTTPS configuration before editing URLs. Avoid redirect loops.
8. Inspect `/robots.txt` and the active sitemap index, commonly `/sitemap_index.xml` with Yoast. Check child page and post sitemaps as well. Their locations and every listed URL must agree on the production HTTPS host. Compare coverage with the intended inventory, including exclusions. Old modification dates alone do not prove an SEO import failed.
9. A non-production environment may skip Yoast's indexable rebuild. Preserve its environment setting. Do not force production mode locally. Verify saved fields separately from rendered tags. If no server CLI is available, use an authorized admin workflow or public checks. Distinguish plugin indexing from Google crawling.
10. After launch verify public pages, the social preview, Search Console ownership and sitemap submission where access has been granted. Use [Rich Results Test](https://search.google.com/test/rich-results) for supported features. A perfect Lighthouse SEO score does not establish rankings or indexing.

## 13. Google PageSpeed Insights, Lighthouse and Core Web Vitals

Treat performance as a design constraint from the first section. When the owner says “Google Speed Insights” or “GSI” in a performance discussion, use **Google PageSpeed Insights (PSI)**. Confirm the meaning if the context instead concerns Google sign-in or another integration.

### Targets and measurements

| Measure | Project objective | Where to investigate first |
|---|---|---|
| Largest Contentful Paint (LCP) | ≤ 2.5 seconds | Hero discovery, server response, font and media loading |
| Cumulative Layout Shift (CLS) | ≤ 0.1 | Header, initial menu state, font swap, embeds, consent, counters |
| Interaction to Next Paint (INP) | ≤ 200 ms | Input handlers, long tasks, layout work and third-party scripts |
| Lighthouse Performance | Aim for 90+ on mobile and desktop | Investigate the measured bottleneck |
| Accessibility, Best Practices and SEO | Aim for 100 and manual verification | Inspect every failed audit and required human check |

Assess [Core Web Vitals](https://web.dev/articles/vitals) at the 75th percentile of field visits, separately for mobile and desktop when the data exists. Lighthouse is a lab test. Total Blocking Time is a diagnostic signal, not a measured INP. “No Data” means insufficient field data. Do not promise a score or present an estimate as a result.

### Repeatable diagnostic procedure

1. Record the URL, build, device, viewport, date, consent state and test conditions. Capture a baseline for the homepage and representative complex templates. Use logged-out production assets. Exercise cold and warm caches. Test a fresh visit and a returning visitor.
2. Use [PageSpeed Insights](https://pagespeed.web.dev/) for public URLs. Use local Lighthouse or DevTools for accessible local builds. Compare several equivalent runs, preferably the median of three. Record FCP, LCP, CLS, TBT, Speed Index and actual resource sizes. Report field metrics separately.
3. For CLS, inspect layout-shift clusters, screenshots and shifted nodes in the Performance panel. The reported node may be the affected element. Inspect preceding siblings, sticky headers, menus, images, fonts and JS initialization. Throttle JavaScript and network separately. Verify the initial layout before initialization and after fonts settle.
4. For LCP, identify the actual element and separate response latency, discovery delay, download time and render delay. Check `currentSrc`, image priority, duplicate requests, CSS background discovery, font requests and unnecessary entrance delays. Avoid marking multiple unrelated assets high priority.
5. For slow interaction, profile real menu opens, accordions, forms, sliders and route transitions. Reduce duplicate handlers, forced layouts, long loops and third-party work. Use native scrolling and event delegation where appropriate. Import only the library modules used by that page.
6. Review unused CSS and JS alongside the bundle report. Remove verified unused libraries and excessive font variants. Avoid splitting very small files into a long dependency chain. Check whether a conditional integration also works on the second Barba route.
7. Check actual response headers for compression, cache lifetimes and content types. Long immutable caching suits content-hashed assets. Stable filenames, HTML, consent, logged-in sessions and dynamic endpoints require appropriate invalidation. Do not apply a blanket year-long cache to the site. Keep server or CDN recommendations separate from theme fixes.
8. Re-run the same tests after the change. Verify the intended layout, keyboard access, consent and SEO still work. If the browser, DNS, production or Lighthouse is unavailable, state exactly what was verified and what remains unmeasured.

### Common failures to prevent

| Symptom | First check | Correction |
|---|---|---|
| Entire `#content` moves up on mobile | Navigation is expanded until the burger script runs | Render the correct closed state before JS |
| Brief unstyled page | Base CSS loaded asynchronously or only through JS | Enqueue critical stylesheet early |
| Text wraps differently after loading | Wrong font URL, missing weight or different fallback metrics | Verify computed fonts, WOFF2, preload and real dimensions |
| Hero loads twice | Preload URL differs from responsive source | Match the exact resource or remove the redundant preload |
| Map occupies only part of its card | Conflicting aspect and height rules or hidden initialization | Give one wrapper ownership of the dimensions |
| Anchor URL loses its fragment | Router response or a second scroll reset | Retain intended hash and apply one scroll after entry |
| Menu or widget works only once | Stale instance after a transition | Scope setup and cleanup to each container |
| Header phone or document link vanishes | Missing options references or stale ACF group | Compare full JSON keys and current option values before restoring |
| SEO looks correct only after refresh | Persistent head contains previous route's metadata | Synchronize route-specific tags during navigation |
| Files work locally but fail on hosting | Case mismatch, missing manifest, old assets or dev URLs | Verify paths and production output against deployed HTML |

## 14. Database and content operations

Use a repeatable, limited migration for substantial changes. Keep it separate from the public theme runtime. A one-off script belongs in `tools/` or an approved temporary directory. Never register migration handlers on public requests. Avoid adding permanent fields or helper code solely to import data.

### Recommended interface for a new migration

| Mode | Guarantee |
|---|---|
| `--check` | Read-only inventory, missing inputs, proposed changes, conflicts and counts |
| `--apply` | Repeat preflight, create and validate backups, apply only approved differences |
| `--verify` | Re-read data in a separate process and compare against expected values |
| `--audit` | Inspect front-end results without changing content |

These modes describe an interface to implement. Do not claim a command exists until you have inspected or created it.

- Confirm the target site URL, database, environment, prefix, active plugins and required templates. Guard local scripts against execution on another site. Resolve the real WordPress root and use WP-CLI in the correct Local site shell.
- Validate all source files and target matches before writing. Fail on missing or ambiguous matches. Resolve by stable source keys, exact slugs and verified post types, never by IDs guessed from another installation. Handle the static homepage separately.
- Back up database and affected media outside the web root. Verify backups are nonempty and contain the required data. Record paths and an actual rollback procedure. Database rollback cannot recover overwritten media. Never restore over newer work without explicit approval.
- Keep writes idempotent. Validate serialized ACF rows through WordPress APIs. Use serialization-aware migration tools for URL changes. Do not use blind SQL replacements on serialized values. Do not overwrite all options to change one key.
- Preserve unaffected fields, translations, menus, term associations, custom order, attachment metadata and manual SEO. Protect editorial changes made since the original export. Do not log secrets or full personal data.
- After applying, verify IDs, field references, counts, file existence and public rendering. A second check should show zero unintended differences. Capture warnings accurately. A successful export alone proves only that the export completed.
- Remove temporary utilities from the release. Before deleting project files, check references and review the exact diff. A tooling cleanup must not modify ACF definitions, theme includes or editorial content.

## 15. Build, release and acceptance

### Development checks

Use the scripts that exist in the current repository. These commands illustrate a typical pnpm-based theme after approval.

```sh
git status --short
git diff --check
pnpm exec tsc --noEmit
pnpm exec eslint src/scripts/main.ts
php -l functions.php
pnpm run build
```

Expand linting to all changed PHP and TypeScript files. Use the repository's test suite when available. Run JSON parsing and recursive field-key checks after ACF changes. Test production output with WordPress, including dynamic imports, widget CSS, local fonts and image fallback. Preserve unrelated work and review the final diff.

### Browser and editorial acceptance checklist

- [ ] Every new assignable template is selectable and assigned appropriately. Automatic hierarchy templates resolve correctly. Each layout renders after saving in ACF. An editor can add, remove, reorder and duplicate supported sections.
- [ ] The actual public values match the approved copy. No lorem ipsum, fake contacts, stale maps, duplicate document placeholders, empty links or invented credentials remain.
- [ ] Menus, posts, categories, global options and fields update the front end. No duplicate content source is silently taking priority.
- [ ] Desktop matches the reference at the correct width. Mobile and tablet work across breakpoints. Long titles, missing images, extra rows and empty content are tested.
- [ ] Direct URL, reload, linked navigation, same-template navigation, hash links, back/forward and repeated visits work. Browser title, canonical, active menu and focus match the current page.
- [ ] Mobile menu and submenus start closed, respond to keyboard and touch, close correctly and remain usable after viewport changes. No first-load jump or horizontal overflow.
- [ ] Forms, consent controls, external links, PDF downloads, images, embeds and videos work. Verify the actual destination of every important file. Test after a Barba transition.
- [ ] Navigation works with keyboard, focus is visible, labels are useful and zoom is usable. Check contrast, reduced motion and semantic headings manually.
- [ ] No new console errors, PHP warnings, missing assets, broken images, duplicate IDs, mixed content or unintentional local references. Test with and without the admin bar where relevant.
- [ ] Check pages using shared components outside the requested change. Pay particular attention to the homepage, an inner Flex page, a detail page, contact and text templates.
- [ ] Record actual SEO and performance checks. Keep incomplete checks visibly pending.

### Release for a client-managed server

Assume production shell access may be unavailable. Prepare a release the owner can apply through the agreed workflow. Local build tools and WP-CLI must not be required on the production server.

1. Establish whether the release changes code, media, field definitions or database content. A theme-only fix normally needs no database import. A change to `acf-json` may require an explicit sync. New or edited content needs a separate content plan.
2. Confirm current production backups and compare live edits before considering a database replacement. Preserve production-only users, submissions, orders, settings and other new records. Use a scoped migration when the live site has diverged.
3. For an approved migration, generate a fresh export after the final content and SEO changes. Verify the actual HTTPS hostname first. Map the source and destination with a serialization-aware tool such as the installed WP Migrate workflow. Recheck URLs after import.
4. For a full theme release include required PHP, Blade views, theme metadata, assets, ACF definitions where applicable, the entire built `dist/` with hidden manifest, and required production Composer dependencies when the server cannot install them. Check the target PHP version and writable Blade cache directory. Do not replace a working production configuration with local environment files.
5. For a patch include every changed runtime dependency. Preserve the correct relative root, for example `wp-content/themes/<active-theme>/…` and `wp-content/uploads/…`. Include only intended media. List the exact contents. Merge files into the existing site. Do not replace an entire uploads directory with a partial archive.
6. Exclude development credentials, logs, database backups, local URLs, caches, `node_modules/`, `stats.html`, raw design exports and migration scripts. Do not accidentally exclude required Composer runtime files or `dist/.vite/manifest.json`.
7. Deploy new hashed assets before switching manifests or use an atomic release. Leave assets referenced by cached HTML available until caches expire. Clear only relevant caches through authorized mechanisms. Preserve a rollback package.
8. Verify public pages over HTTPS, real response codes, redirects, robots and sitemap URLs, social images, layout, consent, mobile navigation, forms and downloads. Repeat PSI on the published build. Never claim that a local test verifies production.

### Final handoff

Reply concisely in the owner's preferred language. Include the outcome, affected areas, exact verification results, material assumptions and remaining limitations. Say explicitly whether the database, media, production or third-party settings changed. If a necessary command must be run by the owner, provide one copyable command with the working directory, its effects, success marker and what to do if it fails. Do not ask the owner to repeat checks already completed.

**Definition of done** — the approved design is accurate and responsive, content remains editable in WordPress, the implementation follows the starter's conventions, transitions and direct visits work, privacy and SEO integrations remain intact, and every claim of verification is supported by an actual check.

END OF TAILBLADE INSTRUCTIONS
