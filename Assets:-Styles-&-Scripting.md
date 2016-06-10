# Styles & Scripting

This page covers the approach to locating and use of assets files managing Styles(CSS/Sass) & JS(jQuery)

These approaches might and can be subject to change with this being an initial set of working approaches.

## Scripting - jQuery/Ajax/JS

## Styles - CSS/Sass

Styling has to date been vanilla CSS, with new templates / template-packs we'll introduce Sass into the mix.

Traditionally we locate styles/JS under the theme root e.g 'bp-legacy' for the moment we will continue this approach but adding a `/sass/` directory and initial primary scss stylesheet. At a later date this may be updated or changed at little cost to progress.

**Building smartly - re-usable styles**

In the general approach to styles with rulesets being described in a modular sense, tightly focussed to the element or component to ensure styles applied to that item/object only and thus highly re-usable we can break those modules up into individual files allowing them to become a de-facto styling block that can be thought of as a baseline for styling that item/object. They will provide enough styles to render that element in a satisfactory manner allowing further styles to be added to enhance as required.

The modules are written as scss partials so take the form of `_activity_update_form.scss` _(hyphens or underscores separating words? for perversity I've used underscores for a change just for these files n.b. the leading underscore is required & is a syntax telling compilers not to build this file to .css)_ 
