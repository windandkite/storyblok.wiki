# Configuration Guide: WindAndKite_Storyblok Module
With the WindAndKite_Storyblok module successfully installed, the next crucial step is to configure it within your Magento 2 admin. This guide will walk you through all the available settings to get your Storyblok integration running smoothly.

## ⚙️ Accessing the Configuration
1. Log in to your Magento Admin Panel.
2. Navigate to Stores > Configuration in the left sidebar.
3. In the left navigation menu, expand the WindAndKite section and then click on Storyblok.
   You'll find all the module's settings organized into several groups.

## 🔑 General Settings
These settings control the core functionality of the module.
- Module Enabled
    - Description: Set to "Yes" to activate the entire Storyblok integration module.
    - Default: Yes 
    - Recommendation: Keep this enabled to use the module. 
- API Token
  - Description: This is your Storyblok Preview API Key. It's absolutely essential for the module to fetch any content from your Storyblok space.
  - How to get it: Refer to the [official Storyblok guide on retrieving access tokens](https://www.storyblok.com/faq/retrieve-and-generate-access-tokens). Ensure you copy the Preview token.
  - Input Type: This field is obscured for security, as it stores a sensitive API key. 
- Webhook Secret
  - Description: Used to verify incoming webhook requests from Storyblok. This is critical for cache invalidation when content changes in Storyblok. The field provides a "Generate New Secret" button.
  - Action: Copy the generated secret from this field and paste it into your Storyblok webhook configuration (usually under Settings > Webhooks in Storyblok).
  - Recommendation: Use a strong, unique secret.
- Developer Mode
  - Description: If set to "Yes", the module will fetch the latest draft version of your Storyblok content. This is incredibly useful during development or when using Storyblok's Visual Editor. When "No", only published content will be fetched.
  - Default: No
  - Recommendation: Set to Yes during development and content creation, No for live production environments.
## 🗺️ Page Routing
These settings control how Storyblok content is routed to specific URLs in your Magento store.
- Enable Page Routing
  - Description: Activates the custom router that allows Storyblok pages to be served for URLs not natively handled by Magento.
  - Default: Yes
  - Recommendation: Keep this enabled to utilize Storyblok's page content.
- Restrict to Folder
  - Description: If set to "Yes", the module will only attempt to route Storyblok content that exists within a specified Storyblok folder path. This helps avoid conflicts and keeps your content organized.
  - Default: No
  - Dependency: This field enables the "Folder Path" field below.
- Folder Path
  - Description: Enter the Storyblok folder path (e.g., 'blog', 'pages') where your routable pages are located. This field is only visible and applicable if "Restrict to Folder" is set to "Yes".
  - Default: pages
  - Example: If your Storyblok pages are structured under your-space/pages/about-us, you'd enter pages here.

## 🌐 Sitemap
Control how your Storyblok stories are included in Magento's XML sitemap for SEO purposes.

- Add Stories to Sitemap
  - Description: Set to "Yes" to automatically include all routable Storyblok stories in your Magento XML sitemap.
  - Default: Yes
  - Recommendation: Generally, keep this enabled for better SEO.
- Priority
  - Description: Defines the priority of Storyblok pages within the sitemap, ranging from 0.0 (lowest) to 1.0 (highest).
  - Default: 0.5
  - Recommendation: Adjust based on the importance of your Storyblok content relative to other Magento pages.
- Change Frequency
  - Description: Indicates to search engines how frequently content on your Storyblok pages is likely to change (e.g., daily, weekly, monthly).
  - Default: weekly
  - Recommendation: Choose a frequency that accurately reflects your content update schedule.
- Exclude Folders
  - Description: Enter a comma-separated list of Storyblok folder paths (e.g., 'drafts,private') to exclude their stories from being added to the Magento sitemap.
  - Recommendation: Use this for content you don't want indexed by search engines.

## 📜 Story List Settings
These settings are relevant if you are displaying lists of Storyblok stories on your Magento storefront.
- Enable Story Lists
  - Description: Set to "Yes" to enable the display of Story Lists, typically for Folder Root stories.
  - Default: Yes
- Stories Per Page
  - Description: Controls the number of stories displayed per page when rendering a story list. Leave this field empty to display all stories on a single page.
  - Default: 25
  - Validation: Must be a positive number.

## 💾 Saving Your Configuration
After making any changes to these settings, always click the Save Config button in the top right corner of the page.

Then, clear your Magento cache to ensure the new settings are immediately active:

```BASH
php bin/magento cache:clean
php bin/magento cache:flush
```

You have now fully configured the `WindAndKite_Storyblok` module! The next step is to dive into Usage & Template Development, where you'll learn how to render your Storyblok content beautifully within your Magento theme.