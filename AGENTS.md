# MageSuite_CategoryIcon

## Overview

- Module: `MageSuite_CategoryIcon`
- Namespace: `MageSuite\CategoryIcon`
- Package: `creativestyle/magesuite-category-icon`
- GitLab repo: `magesuite/category-icon`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Catalog`: category image attribute backend, image uploader and admin form

## Summary

Adds the store-scoped category image attribute `category_icon` with an uploader in the category form, allows SVG uploads for category images, and provides `Helper/CategoryIcon.php` to build the icon URL and detect its MIME type. MageSuite navigation uses the helper to show icons in the main menu and offcanvas, rendering SVGs differently from raster images.

## Features

### 1. Category icon attribute and helper (LED-2205)

- Entry: `Setup/InstallData.php` (legacy install), uploader field in `view/adminhtml/ui_component/category_form.xml` and `catalogstaging_category_update_form.xml` (fieldset `content`, posts to `catalog/category_image/upload`); `Helper/CategoryIcon.php`
- DB: category attribute `category_icon` (varchar, backend `Magento\Catalog\Model\Category\Attribute\Backend\Image`, store scope, group Content)
- Logic:
  - `getUrl()` accepts a file name, a path with `/media/catalog/category/`, or the uploader array (`[0]['name']`); returns `<media URL>catalog/category/<file>`; throws `LocalizedException` for other non-empty values
  - `getMimeType()` resolves the file under `pub/` + `/media/catalog/category/`, returns null when the file is missing (LED-2205), else `mime_content_type()`
- Gotchas:
  - used by `magesuite-navigation` (`Model/Navigation/Item::getCategoryIcon()` / `getCategoryIconMimeType()`) and theme-creativeshop `MageSuite_Navigation/templates/main/bar.phtml`, which inlines SVGs by MIME type; keep both method contracts
  - `getMimeType()` reads from the `pub` directory, so it assumes media under `pub/media`

### 2. SVG upload for category images

- Entry: `etc/di.xml` (global) adds `svg` / `image/svg+xml` to virtual type `Magento\Catalog\CategoryImageUpload`
- Gotchas:
  - applies to every category image uploader (also the core category image), not just the icon

## Tests

- `Test/Integration/Helper/CategoryIconTest.php`: URL for plain and media-prefixed paths, MIME type of JPG and SVG
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-category-icon/Test/Integration/` (run as in `mgs-cli`)
