This guide delves into how to create and structure your custom `.phtml` templates in Magento 2 to render the content fetched from Storyblok. The `WindAndKite_Storyblok` module is designed to give you maximum control, acting as a bridge that delivers Storyblok content into your Magento theme's hands.

## 🎨 The Templating Philosophy: Your Canvas
A core design principle of `WindAndKite_Storyblok` is to provide full control to theme developers over how Storyblok content is rendered. The module fetches the raw Storyblok data and passes it to Magento's templating system, allowing you to build pixel-perfect designs without being constrained by opinionated pre-built components.

The module provides foundational Magento Blocks and default layouts to establish a basic system:
- `WindAndKite\Storyblok\Block\Story`: The main block responsible for fetching and holding the Storyblok story data.
- `WindAndKite\Storyblok\Block\Block`: Used for rendering individual Storyblok components (called "bloks") within a story.
- `WindAndKite\Storyblok\Block\StoryList`: Extends Story and is designed for displaying collections of stories, such as blog archives.

These blocks utilize Magento's `.phtml` templates (e.g., `storyblok_page_view.xml` references `WindAndKite_Storyblok::story/page.phtml`). Your task as a theme developer is to create custom `.phtml` templates that correspond to your Storyblok content types and components, utilizing the data provided by these blocks.

## 🏗️ The Templating Structure: How it Works
The module maps your Storyblok content types and components ("bloks") to specific .phtml template files within your Magento theme. This mapping allows you to define exactly how each piece of Storyblok content is presented.

The general template path follows this pattern:

WindAndKite_Storyblok::[template_dir]/[component_name].phtml

Where:
- WindAndKite_Storyblok is the fixed module identifier for all templates.
- [template_dir] is determined by the Magento Block class (block or story).
- [component_name] is derived from the Storyblok component's _blok field (e.g., page, hero, grid). It's typically converted to lowercase and snake_case if it's PascalCase or kebab-case in Storyblok.

**Module's Core Blocks and Their Template Directories:**
The WindAndKite_Storyblok module provides key Magento Blocks, each pre-configured to look for templates in specific directories:
- `WindAndKite\Storyblok\Block\Story`:
    - Responsible for rendering a full Storyblok "Story" (typically a page).
    - Its `TEMPLATE_DIR` is set to `'story'`.
    - Thus, Storyblok "Page" content type usually maps to WindAndKite_Storyblok::story/page.phtml.
- `WindAndKite\Storyblok\Block\Block`:
    - Responsible for rendering individual Storyblok "Components" (often referred to as "bloks" in Storyblok).
    - Its `TEMPLATE_DIR` is set to `'block'`.
    - A Storyblok component named Hero would look for WindAndKite_Storyblok::block/hero.phtml. A TwoColumn component would look for WindAndKite_Storyblok::block/two_column.phtml.

You can find these `TEMPLATE_DIR` constants defined in the respective block files (`AbstractStoryblok.php`, `Block.php`, `Story.php`, `StoryList.php`).

📄 Page-Level Templates (Stories)
When the custom router matches a Storyblok story, it dispatches the request to the `storyblok/page/view` action, which uses a layout handle to render the main Storyblok content.

The primary layout file for Storyblok pages is `view/frontend/layout/storyblok_page_view.xml`. This XML file references the `WindAndKite_Storyblok\Block\Story` block and assigns a default template:

```XML
<!-- view/frontend/layout/storyblok_page_view.xml -->
<block name="storyblok.content"
       class="WindAndKite\Storyblok\Block\Story"
       template="WindAndKite_Storyblok::story/page.phtml">
</block>
```

This means your main Storyblok page content will typically be rendered by `story/page.phtml`.
`story/page.phtml` (Example from module's default):

```PHP
<?php
/** @var \WindAndKite\Storyblok\Block\Story $block */
declare(strict_types=1);
?>
<?= /** @noEscape */ $block->getContentHtml() ?>
<?php if ($storyblokList = $block->getChildBlock('storyblok.list')): ?>
    <?= /** @noEscape */ $storyblokList->setStory($this->getStory())->toHtml() ?>
<?php endif ?>
```
In this example, `$block->getContentHtml()` is the crucial method that iterates through the main content blocks of your Storyblok page and renders each individual component using its corresponding template (which brings us to the next section!).

## 🧱Component-Level Templates (Bloks)
Storyblok content is built using a component-based approach, where a "Story" is composed of multiple nested "Bloks" (components). For each Storyblok component you define (e.g., `Hero`, `RichText`, `ImageGallery`), you will need to create a corresponding `.phtml` template.

These templates are rendered by the `WindAndKite\Storyblok\Block\Block` class, meaning they reside in the block template directory.

**Example: Creating a Hero component template**

If you have a Storyblok component named Hero, you would create a template file in your theme:
`app/design/frontend/[Your_Vendor]/[Your_Theme]/WindAndKite_Storyblok/templates/block/hero.phtml`

Inside `hero.phtml`:
```PHP
<?php
/** @var \WindAndKite\Storyblok\Block\Block $block */
declare(strict_types=1);

// Access Storyblok data passed to this block
$blokData = $block->getBlock()->getData(); // Get the raw data for this component
$title = $block->getTitle(); // Example of magic method access for a 'title' field
$description = $block->getDescription();
$image = $block->getImageAsset(); // For asset fields
?>

<div class="storyblok-hero">
    <?php if ($image): ?>
        <img src="<?= $block->escapeUrl($image->getUrl()) ?>" alt="<?= $block->escapeHtml($image->getAlt()) ?>" />
    <?php endif; ?>
    <h1><?= $block->escapeHtml($title) ?></h1>
    <p><?= $block->escapeHtml($description) ?></p>
    <?php // Example: If your Hero component has a 'cta_buttons' field of type 'Bloks' ?>
    <?php // echo $block->getCtaButtonsHtml(); // Renders nested blocks automatically ?>
</div>
```

**Key takeaways for component templates:**
- **Single Root Element (Crucial for Visual Editor):** Each `.phtml` template for a Storyblok component must have a single, outermost HTML element. If your template needs to render multiple elements, they should all be wrapped inside one parent container (e.g., a `<div>`). This is a critical requirement for the Storyblok Visual Editor's Bridge (`storyblok-v2-latest.js`) to correctly identify and update individual blocks when content is edited. The module's `Block::_toHtml()` method automatically prefixes the template output with the necessary `_editable` HTML attribute, which relies on this single root element structure.
- **`$block` context:** Within these templates, the `$block` variable refers to an instance of `WindAndKite\Storyblok\Block\Block`.
- **Accessing Data:** You can access the Storyblok component's fields via magic methods (e.g., `$block->getTitle()`) or by directly getting the raw data (`$block->getBlock()->getData()`).
- **Accessing Rendered HTML for Rich Text/Nested Blocks:** For fields that contain rich text or nested Storyblok blocks, you can use a magic getter with the Html suffix (e.g., `$block->getDescriptionHtml()` or `$block->getYourNestedBlocksFieldNameHtml()`). This will automatically pass the field's content through the module's rendering service (`FieldRenderer`) to convert it into HTML, making it ready for direct output in your template. More details on data access are covered in the Accessing Storyblok Data guide.
- **Nesting Components:** If your Storyblok components contain nested bloks (e.g., a "Section" component containing multiple "Content" components), you will use the magic `getFieldNameHtml()` method on the parent block for the field containing the nested bloks. This method leverages the `FieldRenderer` to iterate and render each child component using its corresponding template.

## 🛡️Fallback Templates
The module includes fallback templates to provide a graceful degradation when a specific Storyblok component's template is missing. These are primarily for development and debugging, ensuring you always see something rather than a blank page or error.
- `WindAndKite_Storyblok::story/fallback.phtml`: Used when a specific template for a Storyblok `Story` (page) cannot be found.
- `WindAndKite_Storyblok::block/fallback.phtml`: Used when a specific template for a Storyblok `Block` (component) cannot be found.

These fallbacks will typically display a message indicating the missing template and dump the raw Storyblok data, which is invaluable for debugging during template creation.

## ➡️What's Next
Now that you understand the templating basics, it's time to dive deeper:

- [**Accessing Storyblok Data**](Accessing-Storyblok-Data)
    - Learn the precise methods for retrieving fields, nested components, and assets from the Storyblok data within your Magento templates.
- [**Working with the Storyblok Visual Editor**](Working-With-Storyblok-Visual_editor)
    - Integrate your Magento theme with Storyblok's real-time visual editor for an enhanced content creation experience.
- [**Displaying Story Lists**](Displaying-Story-Lists)
    - Detailed instructions on how to use the StoryList block to create paginated content archives.
