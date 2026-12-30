# Tag Module

## v13.1.1 (2026-12-30)
 * Czech wording: "Tagy" instead of "Štítky", as the Blog module says; "Namespace" stays in English

## v13.1 (2026-12-30)
 * [FEATURE] the module holds its own translation strings, with Czech added; update together with the Translation module v13.2, which no longer carries them

## v13.0 (2026-12-06)
 * JabiruCMS 13: Laravel 13 and PHP 8.5

## v9.0 (2026-08-04)
 * JabiruCMS on Laravel 9
 * tags are loaded together with their items, and an item can be asked whether it has a tag

## AsgardCMS, not released
 * [ADDED] Laravel 5.6 compatibility

## v3.5.3
 * [CHANGED] Set tags only if passed any

## v3.4.0
 * [CHANGED] Using new <code>remember</code> method in the <code>CacheTagDecorator</code>

## v3.0.0
 * [ADDED] Created a vue component for the tags input
 * [CHANGED] The tag menu item weight has been changed to <code>50</code>.

## v2.5.0
 * [ADDED] Create and trigger events when tags are created and updated
 * [ADDED] Trigger event before a tag is created (<code>TagIsCreating</code>) allow data to be changed
 * [ADDED] Trigger event before a tag is updated (<code>TagIsUpdating</code>) allow data to be changed
 * [CHANGED] Using the @push js stacks over the scripts section
 * [CHANGED] Using the @push css stacks over the styles section
 * [CHANGED] Sidebar is now loaded via the <code>BuildingSidebar</code> hook

## v2.1.0
 * [CHANGED] Fixed tags not being removed probably on update & delete

## v2.0.0
 * [ADDED] Initial Release
