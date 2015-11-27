Alcatraz includes a number of hooks that can be used to safely modify things and add new content sections. While all templates can be overridden from a child theme, it is often easier to use a hook, and it is a bit more update friendly. In general it's better to use the hooks for all modifications except those to individual entries. Adding new content-* templates is the preferred method for modifying individual entries.

Here is a list of all the hooks with some example use cases:

**Actions:**

***alcatraz_before***

This hook fires immediately after the opening `<body>` tag, making it ideal for modifying other hooks (either changing priorities or using remove_action), or outputting any scripts that require being immediately inside the opening `<body>` tag. It fires before the opening `<div>` that wraps the page content, so it is not recommended to output any visible content on this hook.

***alcatraz_before_header***

This hook fires just inside the opening `<div>` that wraps the page content, just after the screen reader skip to content link, and just before the opening `<header>` tag, making it the first good hook to use to output content at the very top of the screen without being inside the `<header>` element, such as a toolbar. Because this hook is outside of the `<header>` tag, content output using this hook will not be affected by the Header Style option.

***alcatraz_before_header_inside***

This hook fires just inside the opening `<header>` tag, but before the `.header-inner` div.

***alcatraz_header***

This is the primary hook used to output most of the header content, including the site title, site description, logo, and header widget areas. It is the only action call inside the `.header-inner` div, so it is the hook to use for any custom content that should be inside `.header-inner`.

***alcatraz_after_header_inside***

This hook first just after the closing `</nav>` tag and just before the closing `<header>` tag, making it ideal for adding content below the nav but still inside the header.

***alcatraz_after_header***

This hook fires after the closing `<header>` tag and before the opening `.site-content` div. This hook and the `alcatraz_before_content` hook essentially fire in the same place, but this one fires first.

***alcatraz_before_content***

This hook fires just before the opening `.site-content` div. This hook at the `alcatraz_after_header` hook essentially fire in the same place, but this hook fires after that hook.

***alcatraz_before_content_inside***



***alcatraz_before_main***



***alcatraz_before_main_inside***



***alcatraz_before_entry***



***alcatraz_after_entry***



***alcatraz_after_main_inside***



***alcatraz_after_main***



***alcatraz_before_primary_sidebar***



***alcatraz_primary_sidebar***



***alcatraz_after_primary_sidebar***



***alcatraz_after_content_inside***



***alcatraz_after_content***



***alcatraz_before_footer***



***alcatraz_footer***



***alcatraz_after_footer***



***alcatraz_after***



**Filters:**