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


In order that we can look to re-using styles in the context of BP and Theme Compat these partial modular files are located not in the theme directories i.e `/bp-legacy/` or `/bp-nouveau/` but under the cores template directory `/bp-templates/` so we have:


    /bp-templates
     shared/
      styles/
     /bp-nouveau


**Using partials:**
In our main scss file i.e buddypress.scss we import the partials as required , we import them at a position dictated by the files structure so mainly these files will import to the beginning of their respective sections i.e:

    /**
    *----------------------------------------------------------
    * @section 2.2 - Pagination
    *----------------------------------------------------------
    */

    // Import our generic pagination styles
    @import "../../shared/styles/_bp_pagination";

    /**
    *-------------------------------------------

The idea here is simply that when and if a new template pack is being created the dev can simply use these files or modules imported into their stylesheet prior to compilation.


These partials wouldn't want to be part of a release build so would likely need to be explicitly excluded from the build process, only available in the src distro.

**Cons**
Not so much a series of pros or cons but this approach isn't necessarily doing something ultra smart and devs could simply copy a complete main file over to edit.