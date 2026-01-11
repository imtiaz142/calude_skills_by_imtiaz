# WordPress.org Submission Checklist

Pre-submission requirements for the Plugin Directory.

---

## Plugin Check Validation

Run the official Plugin Check plugin before submission:

```bash
# Install Plugin Check
wp plugin install plugin-check --activate

# Run checks via WP-CLI
wp plugin check my-plugin

# Or use the admin UI at Tools > Plugin Check
```

All errors must be fixed. Warnings should be reviewed and addressed if applicable.

---

## Code Quality

### PHP Compatibility

```bash
# Test with PHP CodeSniffer
composer require phpcompatibility/php-compatibility
phpcs --standard=PHPCompatibility --runtime-set testVersion 8.0- my-plugin/

# Or use WP-CLI
wp plugin check my-plugin --checks=php_compatibility
```

### WordPress Coding Standards

```bash
# Install WPCS
composer require wp-coding-standards/wpcs
phpcs --config-set installed_paths vendor/wp-coding-standards/wpcs

# Run checks
phpcs --standard=WordPress my-plugin/
```

### Debug Mode Testing

Test with all debug options enabled in `wp-config.php`:

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', true );
define( 'SCRIPT_DEBUG', true );
define( 'SAVEQUERIES', true );
```

Verify:
- [ ] No PHP errors, warnings, or notices
- [ ] No deprecated function usage
- [ ] No JavaScript console errors
- [ ] All queries are optimized

---

## Security Review

### Checklist

- [ ] All user input sanitized
- [ ] All output escaped
- [ ] All SQL queries use `$wpdb->prepare()`
- [ ] All forms have nonce fields
- [ ] All form handlers verify nonces
- [ ] All admin actions check capabilities
- [ ] All AJAX handlers use `check_ajax_referer()`
- [ ] All REST endpoints have `permission_callback`
- [ ] No direct file access possible (ABSPATH check)
- [ ] No sensitive data exposed in error messages
- [ ] No hardcoded credentials or API keys
- [ ] File uploads validate file types properly

### Common Security Issues

| Issue | Solution |
|-------|----------|
| Unescaped output | Use `esc_html()`, `esc_attr()`, `esc_url()` |
| SQL injection | Use `$wpdb->prepare()` |
| CSRF | Use `wp_nonce_field()` and `wp_verify_nonce()` |
| Unauthorized access | Use `current_user_can()` |
| Path traversal | Use `sanitize_file_name()`, validate paths |

---

## readme.txt Validation

### Validate Format

Use the official validator: https://wordpress.org/plugins/developers/readme-validator/

### Required Fields

- [ ] Plugin name (first line, in `=== ===`)
- [ ] Contributors (WordPress.org usernames)
- [ ] Tags (max 5, comma-separated)
- [ ] Requires at least (WordPress version)
- [ ] Tested up to (WordPress version)
- [ ] Stable tag (must match plugin version)
- [ ] Requires PHP
- [ ] License (must be GPL-compatible)
- [ ] Short description (max 150 chars)
- [ ] Description section
- [ ] Changelog section

### Content Checks

- [ ] No "WordPress" in plugin name (trademark)
- [ ] No other trademarked terms
- [ ] No competitor plugin names
- [ ] Accurate feature descriptions
- [ ] Screenshots match current version
- [ ] Changelog is up to date

---

## Plugin Header

Verify main plugin file header:

```php
<?php
/**
 * Plugin Name:       My Plugin Name
 * Plugin URI:        https://example.com/my-plugin
 * Description:       Brief description of the plugin.
 * Version:           1.0.0
 * Requires at least: 6.2
 * Tested up to:      6.7
 * Requires PHP:      8.0
 * Author:            Your Name
 * Author URI:        https://example.com
 * License:           GPL v2 or later
 * License URI:       https://www.gnu.org/licenses/gpl-2.0.html
 * Text Domain:       my-plugin
 * Domain Path:       /languages
 */
```

---

## Naming Requirements

### Plugin Slug

- [ ] Lowercase letters, numbers, hyphens only
- [ ] No "WordPress" or "WP" prefix
- [ ] No trademarked terms
- [ ] Descriptive but concise
- [ ] Unique (check existing plugins)

### Function/Class Prefixes

- [ ] All functions prefixed uniquely
- [ ] All classes prefixed or namespaced
- [ ] All global variables prefixed
- [ ] All option names prefixed
- [ ] All custom post types prefixed
- [ ] All shortcodes prefixed

---

## External Connections

### Disclosure Requirements

If plugin connects to external services:

- [ ] Disclosed in readme.txt description
- [ ] Service terms of service linked
- [ ] Service privacy policy linked
- [ ] User consent obtained before data transmission
- [ ] Option to disable external connections

### API Keys

- [ ] No hardcoded API keys
- [ ] Users provide their own keys
- [ ] Keys stored securely (not in plain text if possible)
- [ ] Keys not exposed in frontend/source

---

## Privacy & Data

### Checklist

- [ ] Privacy Policy section in readme.txt
- [ ] No tracking without user consent
- [ ] Personal data handling documented
- [ ] Data retention policy defined
- [ ] Export/delete hooks implemented (if storing user data)

### GDPR Compliance (if applicable)

```php
// Register data exporter
add_filter( 'wp_privacy_personal_data_exporters', 'myplugin_register_exporter' );

// Register data eraser
add_filter( 'wp_privacy_personal_data_erasers', 'myplugin_register_eraser' );
```

---

## Assets Preparation

### Plugin Banner

- [ ] `assets/banner-772x250.png` (standard)
- [ ] `assets/banner-1544x500.png` (retina)
- [ ] No text that won't translate
- [ ] Represents plugin functionality

### Plugin Icon

- [ ] `assets/icon-128x128.png` (standard)
- [ ] `assets/icon-256x256.png` (retina)
- [ ] Or `assets/icon.svg` (vector)
- [ ] Simple, recognizable at small sizes

### Screenshots

- [ ] Named `screenshot-1.png`, `screenshot-2.png`, etc.
- [ ] Placed in `assets/` folder
- [ ] Described in readme.txt Screenshots section
- [ ] Show actual plugin functionality
- [ ] Reasonable file sizes (optimize images)

---

## Final Pre-Submission

### File Structure

```
my-plugin/
├── my-plugin.php           # Main file
├── readme.txt              # Required
├── LICENSE                 # GPL v2 or later
├── uninstall.php           # Cleanup on uninstall
├── includes/
├── admin/
├── public/
├── languages/
│   └── my-plugin.pot       # Translation template
└── assets/                 # For WordPress.org (banner, icon, screenshots)
```

### Checklist

- [ ] Plugin Check passes with no errors
- [ ] No PHP errors in debug mode
- [ ] Tested on latest WordPress version
- [ ] Tested on minimum supported WordPress version
- [ ] Tested on PHP 8.0+
- [ ] readme.txt validates successfully
- [ ] All assets prepared and optimized
- [ ] Version numbers match (plugin header = readme stable tag)
- [ ] Changelog updated
- [ ] Text domain matches plugin slug
- [ ] POT file generated
- [ ] GPL-compatible license included
- [ ] No minified files without source
- [ ] No unnecessary files (tests, build configs for production)

---

## Review Timeline

### Expected Timeframes

| Stage | Duration |
|-------|----------|
| Initial review | 1-7 business days |
| Follow-up reviews | 1-3 business days |
| Post-approval | Live immediately after first SVN commit |

### Tips for Faster Approval

- Ensure Plugin Check passes with zero errors before submitting
- Write a clear, complete readme.txt
- Respond to reviewer feedback within 7 days (submissions auto-close after extended inactivity)
- Don't argue with reviewers — fix issues and resubmit
- Check spam folder for WordPress.org emails

### Common Rejection Reasons

- Security issues (unescaped output, missing nonces)
- Undisclosed external service connections
- GPL-incompatible code or libraries
- Trademark violations in plugin name
- Missing or invalid readme.txt
- Calling remote files without user consent

---

## Submission Process

1. **Create Account**: https://wordpress.org/plugins/developers/add/
2. **Prepare ZIP**: Create clean ZIP without development files
3. **Submit**: Upload through developer portal
4. **Wait**: Review typically takes 1-7 days
5. **Respond**: Address any reviewer feedback promptly
6. **Approved**: Set up SVN access and commit

### After Approval

```bash
# Clone your SVN repo
svn co https://plugins.svn.wordpress.org/my-plugin my-plugin-svn

# Add files to trunk
cd my-plugin-svn/trunk
# Copy plugin files here

# Add assets
cd ../assets
# Add banner-772x250.png, icon-256x256.png, etc.

# Commit
svn add --force .
svn ci -m "Initial release 1.0.0"

# Tag release
svn cp trunk tags/1.0.0
svn ci -m "Tagging version 1.0.0"
```
