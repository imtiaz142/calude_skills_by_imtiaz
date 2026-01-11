# Hooks Reference

Common WordPress hooks with usage examples.

---

## Plugin Lifecycle

### Activation

```php
register_activation_hook( __FILE__, 'myplugin_activate' );

function myplugin_activate() {
    // Create database tables
    myplugin_create_tables();

    // Add default options
    add_option( 'myplugin_version', '1.0.0' );
    add_option( 'myplugin_options', array(
        'enabled' => true,
    ) );

    // Register CPTs and flush rewrite
    myplugin_register_post_types();
    flush_rewrite_rules();

    // Set activation flag
    set_transient( 'myplugin_activated', true, 30 );
}
```

### Deactivation

```php
register_deactivation_hook( __FILE__, 'myplugin_deactivate' );

function myplugin_deactivate() {
    // Flush rewrite rules
    flush_rewrite_rules();

    // Clear scheduled events
    wp_clear_scheduled_hook( 'myplugin_cron_event' );

    // Optionally clean up (usually leave data for reactivation)
}
```

### Uninstall

```php
// In uninstall.php
if ( ! defined( 'WP_UNINSTALL_PLUGIN' ) ) {
    exit;
}

// Delete options
delete_option( 'myplugin_options' );
delete_option( 'myplugin_version' );

// Delete post meta
delete_post_meta_by_key( '_myplugin_meta' );

// Delete custom tables
global $wpdb;
$wpdb->query( "DROP TABLE IF EXISTS {$wpdb->prefix}myplugin_table" );

// Delete user meta
delete_metadata( 'user', 0, '_myplugin_user_meta', '', true );
```

---

## Initialization Hooks

### plugins_loaded

Runs after all plugins are loaded. Best for:
- Plugin initialization
- Loading text domain
- Checking dependencies

```php
add_action( 'plugins_loaded', 'myplugin_init' );

function myplugin_init() {
    // Load textdomain
    load_plugin_textdomain(
        'myplugin',
        false,
        dirname( plugin_basename( __FILE__ ) ) . '/languages'
    );

    // Check dependencies
    if ( ! class_exists( 'WooCommerce' ) ) {
        add_action( 'admin_notices', 'myplugin_wc_missing_notice' );
        return;
    }

    // Initialize plugin
    myplugin_load_classes();
}
```

### init

Runs after WordPress is fully loaded. Best for:
- Registering post types
- Registering taxonomies
- Registering shortcodes

```php
add_action( 'init', 'myplugin_register_things' );

function myplugin_register_things() {
    // Register CPT
    register_post_type( 'product', $args );

    // Register taxonomy
    register_taxonomy( 'product_category', 'product', $args );

    // Register shortcode
    add_shortcode( 'myplugin', 'myplugin_shortcode' );
}
```

### admin_init

Runs on admin pages. Best for:
- Registering settings
- Admin-only initialization

```php
add_action( 'admin_init', 'myplugin_admin_init' );

function myplugin_admin_init() {
    // Register settings
    register_setting( 'myplugin_group', 'myplugin_options' );

    // Check for updates
    myplugin_check_updates();
}
```

---

## Asset Hooks

### wp_enqueue_scripts

Frontend assets only.

```php
add_action( 'wp_enqueue_scripts', 'myplugin_frontend_assets' );

function myplugin_frontend_assets() {
    // Only on specific pages
    if ( ! is_singular( 'product' ) ) {
        return;
    }

    wp_enqueue_style(
        'myplugin-style',
        MYPLUGIN_URL . 'public/css/style.css',
        array(),
        MYPLUGIN_VERSION
    );

    wp_enqueue_script(
        'myplugin-script',
        MYPLUGIN_URL . 'public/js/script.js',
        array( 'jquery' ),
        MYPLUGIN_VERSION,
        true  // In footer
    );

    wp_localize_script( 'myplugin-script', 'mypluginData', array(
        'ajaxUrl' => admin_url( 'admin-ajax.php' ),
        'nonce'   => wp_create_nonce( 'myplugin_nonce' ),
    ) );
}
```

### admin_enqueue_scripts

Admin assets only.

```php
add_action( 'admin_enqueue_scripts', 'myplugin_admin_assets' );

function myplugin_admin_assets( $hook ) {
    // Only on our pages
    if ( strpos( $hook, 'myplugin' ) === false ) {
        return;
    }

    wp_enqueue_style( 'myplugin-admin', MYPLUGIN_URL . 'admin/css/admin.css' );
    wp_enqueue_script( 'myplugin-admin', MYPLUGIN_URL . 'admin/js/admin.js' );
}
```

---

## Content Hooks

### the_content

Modify post content.

```php
add_filter( 'the_content', 'myplugin_add_cta' );

function myplugin_add_cta( $content ) {
    if ( ! is_singular( 'post' ) || ! in_the_loop() || ! is_main_query() ) {
        return $content;
    }

    $cta = '<div class="myplugin-cta">Subscribe for more!</div>';
    return $content . $cta;
}
```

### the_title

Modify post title.

```php
add_filter( 'the_title', 'myplugin_modify_title', 10, 2 );

function myplugin_modify_title( $title, $post_id ) {
    if ( get_post_type( $post_id ) === 'product' ) {
        $price = get_post_meta( $post_id, '_price', true );
        if ( $price ) {
            $title .= ' - $' . $price;
        }
    }
    return $title;
}
```

---

## AJAX Hooks

```php
// For logged-in users
add_action( 'wp_ajax_myplugin_action', 'myplugin_ajax_handler' );

// For non-logged-in users
add_action( 'wp_ajax_nopriv_myplugin_action', 'myplugin_ajax_handler' );

function myplugin_ajax_handler() {
    // Verify nonce
    check_ajax_referer( 'myplugin_nonce', 'nonce' );

    // Check capability if needed
    if ( ! current_user_can( 'edit_posts' ) ) {
        wp_send_json_error( 'Unauthorized' );
    }

    // Process
    $data = sanitize_text_field( $_POST['data'] );
    $result = myplugin_process( $data );

    // Response
    if ( $result ) {
        wp_send_json_success( $result );
    } else {
        wp_send_json_error( 'Processing failed' );
    }
}
```

---

## REST API Hooks

```php
add_action( 'rest_api_init', 'myplugin_register_routes' );

function myplugin_register_routes() {
    register_rest_route( 'myplugin/v1', '/data', array(
        'methods'             => 'GET',
        'callback'            => 'myplugin_get_data',
        'permission_callback' => '__return_true',
    ) );
}
```

---

## Cron Hooks

```php
// Schedule on activation
register_activation_hook( __FILE__, 'myplugin_schedule_cron' );

function myplugin_schedule_cron() {
    if ( ! wp_next_scheduled( 'myplugin_daily_event' ) ) {
        wp_schedule_event( time(), 'daily', 'myplugin_daily_event' );
    }
}

// Handle the event
add_action( 'myplugin_daily_event', 'myplugin_do_daily_task' );

function myplugin_do_daily_task() {
    // Cleanup old data
    // Send reports
    // etc.
}

// Clear on deactivation
register_deactivation_hook( __FILE__, 'myplugin_clear_cron' );

function myplugin_clear_cron() {
    wp_clear_scheduled_hook( 'myplugin_daily_event' );
}
```

---

## Common Filter Hooks

### body_class

```php
add_filter( 'body_class', 'myplugin_body_class' );

function myplugin_body_class( $classes ) {
    if ( is_singular( 'product' ) ) {
        $classes[] = 'has-product';
    }
    return $classes;
}
```

### plugin_action_links

```php
add_filter( 'plugin_action_links_' . plugin_basename( __FILE__ ), 'myplugin_action_links' );

function myplugin_action_links( $links ) {
    $settings = '<a href="' . admin_url( 'options-general.php?page=myplugin' ) . '">' .
                __( 'Settings', 'myplugin' ) . '</a>';
    array_unshift( $links, $settings );
    return $links;
}
```

### wp_mail

```php
add_filter( 'wp_mail_from', 'myplugin_mail_from' );
function myplugin_mail_from( $email ) {
    return 'noreply@example.com';
}

add_filter( 'wp_mail_from_name', 'myplugin_mail_from_name' );
function myplugin_mail_from_name( $name ) {
    return 'My Plugin';
}
```

---

## Hook Priority & Arguments

```php
// Default priority is 10
add_action( 'init', 'run_first', 5 );       // Runs earlier
add_action( 'init', 'run_normal' );          // Priority 10
add_action( 'init', 'run_last', 99 );        // Runs later

// Multiple arguments
add_filter( 'the_title', 'my_filter', 10, 2 );  // Accepts 2 args

function my_filter( $title, $post_id ) {
    return $title;
}
```

---

## Creating Custom Hooks

```php
// Action hook
do_action( 'myplugin_before_process', $data );
// Process...
do_action( 'myplugin_after_process', $result );

// Filter hook
$value = apply_filters( 'myplugin_modify_value', $value, $context );

// Usage by others
add_action( 'myplugin_before_process', 'other_plugin_callback' );
add_filter( 'myplugin_modify_value', 'other_plugin_filter', 10, 2 );
```
