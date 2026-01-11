# Internationalization (i18n) Patterns

Making plugins translation-ready.

---

## Loading Text Domain

Load in `plugins_loaded` or `init` hook:

```php
add_action( 'plugins_loaded', 'myplugin_load_textdomain' );

function myplugin_load_textdomain() {
    load_plugin_textdomain(
        'myplugin',                                    // Text domain
        false,                                          // Deprecated
        dirname( plugin_basename( __FILE__ ) ) . '/languages'
    );
}
```

For plugins in `mu-plugins`:

```php
load_muplugin_textdomain( 'myplugin', '/languages' );
```

---

## Translation Functions

### Basic Functions

```php
// Return translated string
$text = __( 'Hello World', 'myplugin' );

// Echo translated string
_e( 'Hello World', 'myplugin' );

// Escape and return
$text = esc_html__( 'Hello World', 'myplugin' );

// Escape and echo
esc_html_e( 'Hello World', 'myplugin' );

// For attributes
$attr = esc_attr__( 'Button label', 'myplugin' );
esc_attr_e( 'Button label', 'myplugin' );
```

### With Context

For ambiguous strings:

```php
// "Post" could mean blog post or to post something
$noun = _x( 'Post', 'noun - a blog post', 'myplugin' );
$verb = _x( 'Post', 'verb - to publish', 'myplugin' );

// Echo with context
_ex( 'Post', 'noun - a blog post', 'myplugin' );

// Escaped versions
esc_html_x( 'Post', 'noun - a blog post', 'myplugin' );
esc_attr_x( 'Post', 'verb - to publish', 'myplugin' );
```

### Plurals

```php
$count = 5;

// Basic plural
$message = sprintf(
    _n(
        '%d item',           // Singular
        '%d items',          // Plural
        $count,              // Number to check
        'myplugin'           // Text domain
    ),
    $count
);

// Plural with context
$message = sprintf(
    _nx(
        '%d item',
        '%d items',
        $count,
        'inventory count',   // Context
        'myplugin'
    ),
    $count
);
```

### With Variables

```php
// Using printf/sprintf
printf(
    /* translators: %s: user name */
    esc_html__( 'Hello, %s!', 'myplugin' ),
    esc_html( $user_name )
);

// Multiple variables
printf(
    /* translators: 1: item count, 2: category name */
    esc_html__( 'Found %1$d items in %2$s', 'myplugin' ),
    $count,
    esc_html( $category )
);
```

---

## Translator Comments

Help translators understand context:

```php
/* translators: %s: date in localized format */
$text = sprintf( __( 'Published on %s', 'myplugin' ), $date );

/* translators: 1: opening link tag, 2: closing link tag */
$text = sprintf(
    __( 'Visit our %1$swebsite%2$s for more info.', 'myplugin' ),
    '<a href="https://example.com">',
    '</a>'
);
```

---

## JavaScript Translations

### Register Script Translations

```php
add_action( 'wp_enqueue_scripts', 'myplugin_enqueue_scripts' );

function myplugin_enqueue_scripts() {
    wp_enqueue_script(
        'myplugin-script',
        MYPLUGIN_URL . 'js/script.js',
        array(),
        MYPLUGIN_VERSION,
        true
    );

    // Set script translations
    wp_set_script_translations(
        'myplugin-script',      // Script handle
        'myplugin',             // Text domain
        MYPLUGIN_DIR . 'languages'
    );
}
```

### Using in JavaScript

```javascript
// Import from wp.i18n
const { __, _n, _x, sprintf } = wp.i18n;

// Basic translation
const text = __( 'Hello World', 'myplugin' );

// With variables
const greeting = sprintf(
    __( 'Hello, %s!', 'myplugin' ),
    userName
);

// Plurals
const message = sprintf(
    _n( '%d item', '%d items', count, 'myplugin' ),
    count
);
```

---

## Generating POT Files

### Using WP-CLI

```bash
# Generate POT file
wp i18n make-pot . languages/myplugin.pot --domain=myplugin

# With headers
wp i18n make-pot . languages/myplugin.pot \
    --domain=myplugin \
    --package-name="My Plugin" \
    --headers='{"Report-Msgid-Bugs-To":"support@example.com"}'

# Include specific file types
wp i18n make-pot . languages/myplugin.pot \
    --domain=myplugin \
    --include="*.php,src/**/*.js"

# Exclude directories
wp i18n make-pot . languages/myplugin.pot \
    --domain=myplugin \
    --exclude="vendor,node_modules,tests"
```

### Generate JSON for JavaScript

```bash
# Convert PO to JSON for wp_set_script_translations
wp i18n make-json languages/myplugin-de_DE.po --no-purge
```

---

## Translation File Naming

### File Naming Convention

```
languages/
├── myplugin.pot                    # Template file
├── myplugin-de_DE.po               # German translation source
├── myplugin-de_DE.mo               # German compiled translation
├── myplugin-fr_FR.po               # French translation source
├── myplugin-fr_FR.mo               # French compiled translation
├── myplugin-de_DE-script-handle.json   # German JS translations
└── myplugin-fr_FR-script-handle.json   # French JS translations
```

### Common Locale Codes

| Language | Locale |
|----------|--------|
| English (US) | en_US |
| English (UK) | en_GB |
| German | de_DE |
| French | fr_FR |
| Spanish | es_ES |
| Italian | it_IT |
| Portuguese (Brazil) | pt_BR |
| Japanese | ja |
| Chinese (Simplified) | zh_CN |
| Arabic | ar |

---

## Best Practices

### Do

```php
// Separate strings for flexibility
__( 'Settings', 'myplugin' );
__( 'Save Changes', 'myplugin' );

// Use placeholders, not concatenation
sprintf( __( 'Hello, %s!', 'myplugin' ), $name );

// Escape output
esc_html_e( 'Click here', 'myplugin' );

// Provide context for ambiguous strings
_x( 'Read', 'past tense', 'myplugin' );
```

### Don't

```php
// Don't concatenate translatable strings
__( 'Hello, ', 'myplugin' ) . $name . __( '!', 'myplugin' );

// Don't translate variables
__( $dynamic_text, 'myplugin' );  // Won't work!

// Don't use HTML in translation strings when avoidable
__( '<strong>Bold text</strong>', 'myplugin' );

// Better approach for HTML:
sprintf(
    /* translators: %s: emphasized text */
    __( '%s is important', 'myplugin' ),
    '<strong>' . esc_html__( 'This', 'myplugin' ) . '</strong>'
);
```

---

## Date and Number Formatting

Use WordPress locale-aware functions:

```php
// Dates
echo date_i18n( get_option( 'date_format' ), $timestamp );
echo wp_date( 'F j, Y', $timestamp );

// Numbers
echo number_format_i18n( $number );
echo number_format_i18n( $number, 2 );  // With decimals
```

---

## RTL Support

For right-to-left languages:

```php
// Check if RTL
if ( is_rtl() ) {
    wp_enqueue_style( 'myplugin-rtl', MYPLUGIN_URL . 'css/rtl.css' );
}
```

CSS approach:

```css
/* style.css */
.myplugin-container {
    margin-left: 20px;
}

/* rtl.css or using [dir="rtl"] */
[dir="rtl"] .myplugin-container {
    margin-left: 0;
    margin-right: 20px;
}
```
