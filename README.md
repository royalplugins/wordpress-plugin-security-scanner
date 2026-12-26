<div align="center">

# WordPress Plugin Security Scanner

**Check a WordPress.org plugin's code for risky patterns before you install it.**

[Scan a plugin](https://royalplugins.com/tools/wordpress-plugin-security-scanner/) · [All free tools](https://royalplugins.com/tools/) · [GuardPress](https://royalplugins.com/guardpress/)

</div>

---

Is this plugin safe to install? Star ratings can't answer that. Pick a plugin from the WordPress.org directory and this free tool reads the current release for you, then grades it from A+ to F.

## What the 19 rules look for

- **Database queries** built with raw input or variables
- **Output and input** that isn't escaped or sanitized
- **Code and command execution**, such as `eval()` or shell calls
- **File handling** with variable paths, and PHP files that can be opened directly
- **Leftovers:** debug output, possible hardcoded passwords, inline scripts and styles

## How to use it

1. Go to the [plugin scanner](https://royalplugins.com/tools/wordpress-plugin-security-scanner/) and type a plugin name, or paste its WordPress.org link.
2. Check the grade and the number of findings in each category.
3. If it scores C or F, ask the developer about those categories.

Plugin authors can copy a badge that shows their grade.

## Questions

**Can I upload a zip or scan a premium plugin?**
No. It works with plugins listed on WordPress.org. Our server downloads the plugin, scans it and deletes the files.

**Does a bad grade prove a plugin is unsafe?**
No. The rules match patterns in PHP files, so some findings turn out to be harmless, and a good grade is no guarantee either. Results don't show line numbers.

**What about plugins I already run?**
[GuardPress](https://royalplugins.com/guardpress/) is our paid plugin that checks installed plugins against published vulnerability data.

## About this repository

You're reading the scanner's product page. There is no source code in this repository; the scanner is hosted at royalplugins.com.

---

More from Royal Plugins: [GuardPress](https://github.com/royalplugins/guardpress) · [Plugin Graveyard](https://github.com/royalplugins/plugin-graveyard) · [WordPress security scanner](https://github.com/royalplugins/wordpress-security-scanner) · [HTTP headers checker](https://github.com/royalplugins/http-headers-checker) · [Royal MCP](https://github.com/royalplugins/royal-mcp)
