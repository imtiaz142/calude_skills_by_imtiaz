---
name: wordpress-plugin-builder
description: |
  Build production-ready WordPress plugins from scratch. This skill should be used when users want to create WordPress plugins including admin settings pages, frontend features, shortcodes, widgets, custom post types, REST API endpoints, or Gutenberg blocks. Handles security, hooks, and WordPress coding standards automatically.
---

# WordPress Plugin Builder

Build secure, standards-compliant WordPress plugins with proper architecture.

## What This Skill Does

- Creates complete plugin file structures from scratch
- Generates admin pages, settings, shortcodes, widgets, custom post types
- Builds Gutenberg blocks with React when needed
- Implements security (nonces, sanitization, escaping, capability checks)
- Follows WordPress coding standards and best practices

## What This Skill Does NOT Do

- Deploy plugins to WordPress.org or marketplaces
- Handle plugin updates/versioning after creation
- Modify WordPress core files
- Create themes (use a theme skill for that)

---

## Before Implementation

Gather context to ensure successful implementation:

| Source | Gather |
|--------|--------|
| **Codebase** | Existing plugins, theme structure, PHP version |
| **Conversation** | Plugin purpose, features needed, target users |
| **Skill References** | Security patterns, hooks, file structures from `references/` |
| **User Guidelines** | Naming conventions, code style preferences |

Only ask user for THEIR requirements (domain expertise is in this skill).

---

## Official Documentation

For complex patterns not covered in references, consult:

| Resource | URL | Use For |
|----------|-----|---------|
| Plugin Handbook | https://developer.wordpress.org/plugins/ | Architecture, best practices |
| Coding Standards | https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/ | Code style |
| Block Editor Handbook | https://developer.wordpress.org/block-editor/ | Gutenberg blocks |
| REST API Handbook | https://developer.wordpress.org/rest-api/ | Custom endpoints |
| Hooks Reference | https://developer.wordpress.org/reference/hooks/ | Action/filter lookup |

---

## Required Clarifications

Before building, gather these details:

### 1. Plugin Identity
- **Name**: Plugin name (will generate slug from this)
- **Description**: One-line purpose
- **Author**: Author name and URI

### 2. Features Needed

| Feature | Examples |
|---------|----------|
| **Admin** | Settings page, dashboard widget, admin notices |
| **Frontend** | Shortcodes, widgets, template modifications |
| **Data** | Custom post types, taxonomies, meta boxes |
| **API** | REST endpoints, AJAX handlers |
| **Blocks** | Gutenberg blocks (specify which) |

### 3. Complexity Assessment

| Complexity | Architecture | When |
|------------|--------------|------|
| **Simple** | Functional/procedural | Single feature, <500 lines |
| **Medium** | OOP with classes | Multiple features, settings |
| **Complex** | OOP + namespaces + Composer | Blocks, REST API, large scope |

## Optional Clarifications

If not specified, use sensible defaults:

| Item | Default |
|------|---------|
| **Text Domain** | Plugin slug (e.g., `my-plugin`) |
| **License** | GPL v2 or later |
| **Minimum PHP** | 8.0 |
| **Minimum WordPress** | 6.2 |
| **Namespace** | PascalCase of plugin name (for complex plugins) |

---

## Plugin File Structure

### Simple Plugin (Single File)

```
plugin-name/
├── plugin-name.php          # Main plugin file with all code
└── readme.txt               # WordPress.org readme (optional)
```

### Standard Plugin (OOP)

```
plugin-name/
├── plugin-name.php          # Bootstrap file
├── includes/
│   ├── class-plugin-name.php        # Main plugin class
│   ├── class-plugin-name-admin.php  # Admin functionality
│   └── class-plugin-name-public.php # Frontend functionality
├── admin/
│   ├── css/
│   ├── js/
│   └── partials/            # Admin view templates
├── public/
│   ├── css/
│   ├── js/
│   └── partials/            # Public view templates
├── languages/               # Translation files
└── readme.txt
```

### Complex Plugin (with Blocks)

```
plugin-name/
├── plugin-name.php
├── includes/
├── admin/
├── public/
├── src/                     # Block source (React/JSX)
│   └── blocks/
│       └── block-name/
│           ├── block.json
│           ├── edit.js
│           ├── save.js
│           ├── index.js
│           └── editor.scss
├── build/                   # Compiled blocks
├── languages/
├── composer.json            # If using Composer
├── package.json             # For block builds
└── readme.txt
```

---

## Main Plugin File Template

```php
<?php
/**
 * Plugin Name:       {Plugin Name}
 * Plugin URI:        {Plugin URI}
 * Description:       {Description}
 * Version:           1.0.0
 * Requires at least: 6.2
 * Requires PHP:      8.0
 * Author:            {Author}
 * Author URI:        {Author URI}
 * License:           GPL v2 or later
 * License URI:       https://www.gnu.org/licenses/gpl-2.0.html
 * Text Domain:       {text-domain}
 * Domain Path:       /languages
 */

// Prevent direct access
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

// Plugin constants
define( '{PREFIX}_VERSION', '1.0.0' );
define( '{PREFIX}_PLUGIN_DIR', plugin_dir_path( __FILE__ ) );
define( '{PREFIX}_PLUGIN_URL', plugin_dir_url( __FILE__ ) );

// Activation/deactivation hooks
register_activation_hook( __FILE__, '{prefix}_activate' );
register_deactivation_hook( __FILE__, '{prefix}_deactivate' );

// Initialize plugin
add_action( 'plugins_loaded', '{prefix}_init' );
```

---

## Security Checklist (MANDATORY)

Every plugin MUST implement:

### 1. Nonces (CSRF Protection)
```php
// Creating nonce field in form
wp_nonce_field( '{prefix}_action', '{prefix}_nonce' );

// Verifying nonce
if ( ! wp_verify_nonce( $_POST['{prefix}_nonce'], '{prefix}_action' ) ) {
    wp_die( 'Security check failed' );
}
```

### 2. Capability Checks
```php
if ( ! current_user_can( 'manage_options' ) ) {
    wp_die( 'Unauthorized access' );
}
```

### 3. Input Sanitization
```php
$text = sanitize_text_field( $_POST['text'] );
$email = sanitize_email( $_POST['email'] );
$url = esc_url_raw( $_POST['url'] );
$textarea = sanitize_textarea_field( $_POST['content'] );
$int = absint( $_POST['number'] );
```

### 4. Output Escaping
```php
echo esc_html( $text );           // In HTML content
echo esc_attr( $value );          // In attributes
echo esc_url( $url );             // URLs
echo esc_textarea( $content );    // Textareas
echo wp_kses_post( $html );       // Allow safe HTML
```

### 5. Database Queries
```php
// ALWAYS use prepare() for user input
$wpdb->prepare(
    "SELECT * FROM {$wpdb->prefix}table WHERE id = %d AND status = %s",
    $id,
    $status
);
```

---

## Common Patterns

### Settings Page

See `references/admin-patterns.md` for complete settings API implementation.

Quick pattern:
```php
add_action( 'admin_menu', '{prefix}_add_menu' );
add_action( 'admin_init', '{prefix}_register_settings' );
```

### Shortcode

```php
add_shortcode( '{prefix}_shortcode', '{prefix}_shortcode_handler' );

function {prefix}_shortcode_handler( $atts, $content = null ) {
    $atts = shortcode_atts( array(
        'id' => '',
        'class' => '',
    ), $atts, '{prefix}_shortcode' );

    ob_start();
    // Output HTML
    return ob_get_clean();
}
```

### Custom Post Type

See `references/cpt-patterns.md` for complete implementation.

### REST API Endpoint

See `references/rest-api-patterns.md` for complete implementation.

### Gutenberg Block

See `references/gutenberg-patterns.md` for React-based block development.

---

## Hooks Reference

### Essential Action Hooks

| Hook | When to Use |
|------|-------------|
| `plugins_loaded` | Initialize plugin, load textdomain |
| `init` | Register CPTs, taxonomies, shortcodes |
| `admin_init` | Register settings, admin-only setup |
| `admin_menu` | Add menu pages |
| `wp_enqueue_scripts` | Enqueue frontend assets |
| `admin_enqueue_scripts` | Enqueue admin assets |
| `wp_ajax_{action}` | Handle logged-in AJAX |
| `wp_ajax_nopriv_{action}` | Handle logged-out AJAX |
| `rest_api_init` | Register REST routes |

### Essential Filter Hooks

| Hook | When to Use |
|------|-------------|
| `the_content` | Modify post content |
| `plugin_action_links_{plugin}` | Add settings link |
| `body_class` | Add body classes |

---

## Anti-Patterns to Avoid

| Don't | Do Instead |
|-------|------------|
| Direct `$_POST`/`$_GET` without sanitization | Always sanitize input |
| Echo without escaping | Always escape output |
| SQL without `$wpdb->prepare()` | Use prepared statements |
| Load assets on every page | Conditional `wp_enqueue_*` |
| Mix HTML in PHP classes | Separate views in partials/ |
| Global functions without prefix | Use prefixes or namespaces |
| Hardcode text strings | Use `__()` and `_e()` for i18n |
| Skip nonce verification | Always verify nonces |

---

## WordPress.org Submission Guidelines

If targeting the WordPress Plugin Directory:

### Naming Rules

- No "WordPress" or "WP" in plugin name (trademark)
- No other trademarked terms (company names, product names)
- Slug: lowercase, numbers, hyphens only

### License Requirements

- Must be GPL v2 or later (or compatible)
- All included libraries must be GPL-compatible
- No "phone home" license validation

### External Connections

- Disclose all external API calls in readme.txt
- Link to service terms and privacy policy
- No tracking without explicit user consent
- Users should be able to disable external connections

### Prohibited Practices

- No obfuscated code
- No minified code without source
- No tracking or analytics without consent
- No affiliate links without disclosure
- No upselling in WordPress admin without clear labels

### Required Steps

1. Run Plugin Check plugin (zero errors)
2. Test with `WP_DEBUG` enabled
3. Validate readme.txt format
4. Prepare assets (banner, icon)

See `references/submission-checklist.md` for complete requirements.

---

## Build Workflow

1. **Clarify** - Gather plugin name, features, complexity
2. **Structure** - Create appropriate file structure
3. **Bootstrap** - Write main plugin file with header
4. **Core** - Implement main functionality
5. **Admin** - Add settings/admin features if needed
6. **Frontend** - Add public-facing features
7. **Security** - Verify all security measures
8. **Assets** - Enqueue CSS/JS properly
9. **i18n** - Add translation support (see `references/i18n-patterns.md`)
10. **Test** - Activate and verify functionality

### For WordPress.org Submission

11. **readme.txt** - Create using `references/readme-template.txt`
12. **Validate** - Run through `references/submission-checklist.md`
13. **Assets** - Prepare banner (772x250) and icon (256x256)
14. **Submit** - Upload to WordPress.org plugin directory

---

## Output Checklist

Before delivering the plugin, verify:

### Structure
- [ ] Main plugin file has complete header comment
- [ ] File organization matches complexity level
- [ ] All PHP files have `if ( ! defined( 'ABSPATH' ) ) exit;`

### Security
- [ ] All forms have nonce fields
- [ ] All handlers verify nonces AND capabilities
- [ ] All user input sanitized before use
- [ ] All output escaped before display
- [ ] All SQL queries use `$wpdb->prepare()`
- [ ] AJAX handlers use `check_ajax_referer()`
- [ ] REST endpoints have `permission_callback`

### Standards
- [ ] Functions/classes use unique prefix or namespace
- [ ] All user-facing strings use `__()` or `_e()`
- [ ] Assets conditionally enqueued (not on every page)
- [ ] No PHP errors, warnings, or notices
- [ ] Activation/deactivation hooks implemented

### Functionality
- [ ] Plugin activates without errors
- [ ] All features work as specified
- [ ] Settings save and load correctly
- [ ] Uninstall cleanup defined (if needed)

---

## Reference Files

| File | Purpose |
|------|---------|
| `references/security-patterns.md` | Complete security implementation |
| `references/admin-patterns.md` | Settings API, menus, notices |
| `references/cpt-patterns.md` | Custom post types, taxonomies, meta |
| `references/rest-api-patterns.md` | REST endpoints, authentication |
| `references/gutenberg-patterns.md` | Block development with React |
| `references/hooks-reference.md` | Common hooks with examples |
| `references/i18n-patterns.md` | Internationalization and translations |
| `references/readme-template.txt` | WordPress.org readme.txt template |
| `references/submission-checklist.md` | Plugin Directory submission requirements |
