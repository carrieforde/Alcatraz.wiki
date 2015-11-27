Alcatraz includes a number of hooks that can be used to safely modify things and add new content sections. While all templates can be overridden from a child theme, it is often easier to use a hook, and it is a bit more update friendly. In general it's better to use the hooks for all modifications except those to individual entries. Adding new content-* templates is the preferred method for modifying individual entries.

Here is a list of all the hooks with some example use cases:

**Actions:**

***alcatraz_before***

This hook fires in the header template immediately after the opening `<body>` tag, making it ideal for modifying other hooks (either changing priorities or using remove_action), or outputting any scripts that require being immediately inside the opening `<body>` tag. It fires before the opening `<div>` that wraps the page content, so it is not recommended to output any visible content on this hook.

***alcatraz_before_header***

This hook fires in the header template just inside the opening `<div>` that wraps the page content, just after the screen reader skip to content link, and just before the opening `<header>` tag, making it the first good hook to use to output content at the very top of the screen without being inside the `<header>` element, such as a toolbar. Because this hook is outside of the `<header>` tag, content output using this hook will not be affected by the Header Style option.

***alcatraz_before_header_inside***

This hook fires in the header template just inside the opening `<header>` tag, but before the `.header-inner` div.

***alcatraz_header***

This is the primary hook used to output most of the header content, including the site title, site description, logo, and header widget areas. It is the only action call inside the `.header-inner` div, so it is the hook to use for any custom content that should be inside `.header-inner`.

***alcatraz_after_header_inside***

This hook fires in the header template just after the closing `</nav>` tag and just before the closing `<header>` tag, making it ideal for adding content below the nav but still inside the header.

***alcatraz_after_header***

This hook fires in the header template just after the closing `</header>` tag and before the opening `.site-content` div. This hook and the `alcatraz_before_content` hook essentially fire in the same place, but this one fires first. This hook is currently used to output the Page Banner widget area.

***alcatraz_before_content***

This hook fires in the header template just before the opening `.site-content` div. This hook at the `alcatraz_after_header` hook essentially fire in the same place, but this hook fires after that hook.

***alcatraz_before_content_inside***

This hook fires in the header template just inside the opening `.site-content` div and just before the opening `.content-area` div.

***alcatraz_before_main***

This hook fires just inside the opening `.content-area` div and just before the `<main>` tag.

***alcatraz_before_main_inside***

This hook fires just inside the `<main>` tag and just before the start of the main content loop, making it ideal for outputting any content that should appear just above the main page/post content.

***alcatraz_before_entry***

This hook fires inside the content-* templates just before the opening `<article>` tag. This hook is inside the loop, making it ideal for adding quick content above a specific post on both archives and single pages.

***alcatraz_after_entry***

This hook fires inside the content-* templates just after the closing `</article>` tag. This hook is inside the loop, making it idea for adding quick content below a specific post on both archives and single pages.

***alcatraz_after_main_inside***

This hook first just after the main loop finishes and just before the closing `</main>` tag.

***alcatraz_after_main***

This hook fires just after the closing `</main>` tag and just before the closing `.content-area` div.

***alcatraz_before_primary_sidebar***

This hook fires just inside the opening `.primary-sidebar` div and just before the Primary Sidebar is output. This hook only fires if the Primary Sidebar is set to output and has at least 1 widget. This hook is ideal for outputting custom content above the Primary Sidebar.

***alcatraz_after_primary_sidebar***

This hook fires just before the closing `.primary-sidebar` div. This hook only fires if the Primary Sidebar is set to output and has at least 1 widget. This hook is ideal for outputting custom content below the Primary Sidebar.

***alcatraz_after_content_inside***

This hook fires in the footer template just before the closing `.site-content` div.

***alcatraz_after_content***

This hook fires in the footer template just after the closing `.site-content` div and before the opening `<footer>` tag. This hook and `alcatraz_before_footer` essentially fire in the same place, but this hook fires before that hook.

***alcatraz_before_footer***

This hook fires in the footer template just before the opening `<footer>` tag. This hook and the `alcatraz_after_content` hook essentially fire in the same place, but this hook fires after that hook.

***alcatraz_footer***

This is the primary hook used to output all content inside the `<footer>` tag. It is the only hook inside the `<footer>` tag, so it the hook to use to output any custom footer content. The footer widget areas and the footer_bottom content are output on this hook.

***alcatraz_after_footer***

This hook fires in the footer template just after the closing `</footer>` tag and just before the the closing `<div>` tag that wraps the page content. This is the last hook that should be used to output content on the page.

***alcatraz_after***

This hook fires in the footer template after the closing `</div>` tag that wraps the page content and just before the call to wp_footer. Because this hook is outside of the page wrapper, it should not be used to output any content that is visible on the screen. Much like wp_footer, this hook can be used to output scripts and other non-visible content and reset things.

**Filters:**