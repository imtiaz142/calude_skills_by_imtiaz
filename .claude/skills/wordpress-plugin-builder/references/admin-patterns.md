# Admin Patterns

Settings pages, menus, and admin functionality.

---

## Adding Menu Pages

### Top-Level Menu

```php
add_action( 'admin_menu', 'myplugin_add_admin_menu' );

function myplugin_add_admin_menu() {
    add_menu_page(
        __( 'My Plugin', 'textdomain' ),     // Page title
        __( 'My Plugin', 'textdomain' ),     // Menu title
        'manage_options',                      // Capability
        'myplugin',                            // Menu slug
        'myplugin_admin_page',                 // Callback function
        'dashicons-admin-generic',             // Icon
        80                                     // Position
    );
}
```

### Submenu Page

```php
add_action( 'admin_menu', 'myplugin_add_submenus' );

function myplugin_add_submenus() {
    // Under Settings menu
    add_options_page(
        __( 'My Plugin Settings', 'textdomain' ),
        __( 'My Plugin', 'textdomain' ),
        'manage_options',
        'myplugin-settings',
        'myplugin_settings_page'
    );

    // Under Tools menu
    add_management_page(
        __( 'My Plugin Tools', 'textdomain' ),
        __( 'My Plugin', 'textdomain' ),
        'manage_options',
        'myplugin-tools',
        'myplugin_tools_page'
    );

    // Under custom parent
    add_submenu_page(
        'myplugin',                            // Parent slug
        __( 'Settings', 'textdomain' ),
        __( 'Settings', 'textdomain' ),
        'manage_options',
        'myplugin-settings',
        'myplugin_settings_page'
    );
}
```

---

## Settings API

### Complete Implementation

```php
// Register settings
add_action( 'admin_init', 'myplugin_register_settings' );

function myplugin_register_settings() {
    // Register setting
    register_setting(
        'myplugin_options_group',              // Option group
        'myplugin_options',                    // Option name
        array(
            'type'              => 'array',
            'sanitize_callback' => 'myplugin_sanitize_options',
            'default'           => array(
                'enabled'     => false,
                'api_key'     => '',
                'max_items'   => 10,
            ),
        )
    );

    // Add section
    add_settings_section(
        'myplugin_general_section',
        __( 'General Settings', 'textdomain' ),
        'myplugin_section_callback',
        'myplugin'
    );

    // Add fields
    add_settings_field(
        'myplugin_enabled',
        __( 'Enable Plugin', 'textdomain' ),
        'myplugin_checkbox_field',
        'myplugin',
        'myplugin_general_section',
        array(
            'label_for' => 'myplugin_enabled',
            'field'     => 'enabled',
        )
    );

    add_settings_field(
        'myplugin_api_key',
        __( 'API Key', 'textdomain' ),
        'myplugin_text_field',
        'myplugin',
        'myplugin_general_section',
        array(
            'label_for' => 'myplugin_api_key',
            'field'     => 'api_key',
        )
    );
}

// Sanitization callback
function myplugin_sanitize_options( $input ) {
    $output = array();

    $output['enabled'] = isset( $input['enabled'] ) ? true : false;
    $output['api_key'] = sanitize_text_field( $input['api_key'] );
    $output['max_items'] = absint( $input['max_items'] );

    return $output;
}

// Section callback
function myplugin_section_callback() {
    echo '<p>' . esc_html__( 'Configure the plugin settings below.', 'textdomain' ) . '</p>';
}

// Checkbox field
function myplugin_checkbox_field( $args ) {
    $options = get_option( 'myplugin_options' );
    $value = isset( $options[ $args['field'] ] ) ? $options[ $args['field'] ] : false;
    ?>
    <input type="checkbox"
           id="<?php echo esc_attr( $args['label_for'] ); ?>"
           name="myplugin_options[<?php echo esc_attr( $args['field'] ); ?>]"
           value="1"
           <?php checked( $value, true ); ?>>
    <?php
}

// Text field
function myplugin_text_field( $args ) {
    $options = get_option( 'myplugin_options' );
    $value = isset( $options[ $args['field'] ] ) ? $options[ $args['field'] ] : '';
    ?>
    <input type="text"
           id="<?php echo esc_attr( $args['label_for'] ); ?>"
           name="myplugin_options[<?php echo esc_attr( $args['field'] ); ?>]"
           value="<?php echo esc_attr( $value ); ?>"
           class="regular-text">
    <?php
}

// Settings page
function myplugin_settings_page() {
    if ( ! current_user_can( 'manage_options' ) ) {
        return;
    }
    ?>
    <div class="wrap">
        <h1><?php echo esc_html( get_admin_page_title() ); ?></h1>
        <form action="options.php" method="post">
            <?php
            settings_fields( 'myplugin_options_group' );
            do_settings_sections( 'myplugin' );
            submit_button();
            ?>
        </form>
    </div>
    <?php
}
```

---

## Admin Notices

```php
// Success notice
function myplugin_admin_notice_success() {
    ?>
    <div class="notice notice-success is-dismissible">
        <p><?php esc_html_e( 'Settings saved successfully!', 'textdomain' ); ?></p>
    </div>
    <?php
}

// Error notice
function myplugin_admin_notice_error() {
    ?>
    <div class="notice notice-error">
        <p><?php esc_html_e( 'An error occurred.', 'textdomain' ); ?></p>
    </div>
    <?php
}

// Conditional notice
add_action( 'admin_notices', 'myplugin_conditional_notice' );

function myplugin_conditional_notice() {
    $screen = get_current_screen();

    // Only show on our plugin page
    if ( $screen->id !== 'toplevel_page_myplugin' ) {
        return;
    }

    if ( isset( $_GET['settings-updated'] ) ) {
        ?>
        <div class="notice notice-success is-dismissible">
            <p><?php esc_html_e( 'Settings saved!', 'textdomain' ); ?></p>
        </div>
        <?php
    }
}
```

---

## Enqueuing Admin Assets

```php
add_action( 'admin_enqueue_scripts', 'myplugin_admin_assets' );

function myplugin_admin_assets( $hook ) {
    // Only load on our plugin pages
    if ( strpos( $hook, 'myplugin' ) === false ) {
        return;
    }

    // CSS
    wp_enqueue_style(
        'myplugin-admin',
        MYPLUGIN_PLUGIN_URL . 'admin/css/admin.css',
        array(),
        MYPLUGIN_VERSION
    );

    // JS
    wp_enqueue_script(
        'myplugin-admin',
        MYPLUGIN_PLUGIN_URL . 'admin/js/admin.js',
        array( 'jquery' ),
        MYPLUGIN_VERSION,
        true
    );

    // Localize
    wp_localize_script( 'myplugin-admin', 'myplugin', array(
        'ajax_url' => admin_url( 'admin-ajax.php' ),
        'nonce'    => wp_create_nonce( 'myplugin_admin' ),
        'i18n'     => array(
            'confirm' => __( 'Are you sure?', 'textdomain' ),
        ),
    ) );
}
```

---

## Settings Link in Plugins List

```php
add_filter( 'plugin_action_links_' . plugin_basename( __FILE__ ), 'myplugin_settings_link' );

function myplugin_settings_link( $links ) {
    $settings_link = sprintf(
        '<a href="%s">%s</a>',
        admin_url( 'options-general.php?page=myplugin-settings' ),
        __( 'Settings', 'textdomain' )
    );
    array_unshift( $links, $settings_link );
    return $links;
}
```

---

## Meta Boxes

```php
add_action( 'add_meta_boxes', 'myplugin_add_meta_box' );

function myplugin_add_meta_box() {
    add_meta_box(
        'myplugin_meta_box',
        __( 'My Plugin Options', 'textdomain' ),
        'myplugin_meta_box_callback',
        'post',                                // Post type
        'side',                                // Context: normal, side, advanced
        'high'                                 // Priority
    );
}

function myplugin_meta_box_callback( $post ) {
    wp_nonce_field( 'myplugin_meta_box', 'myplugin_meta_box_nonce' );

    $value = get_post_meta( $post->ID, '_myplugin_meta', true );
    ?>
    <label for="myplugin_meta">
        <?php esc_html_e( 'Value:', 'textdomain' ); ?>
    </label>
    <input type="text"
           id="myplugin_meta"
           name="myplugin_meta"
           value="<?php echo esc_attr( $value ); ?>"
           class="widefat">
    <?php
}

add_action( 'save_post', 'myplugin_save_meta_box' );

function myplugin_save_meta_box( $post_id ) {
    // Verify nonce
    if ( ! isset( $_POST['myplugin_meta_box_nonce'] ) ||
         ! wp_verify_nonce( $_POST['myplugin_meta_box_nonce'], 'myplugin_meta_box' ) ) {
        return;
    }

    // Check autosave
    if ( defined( 'DOING_AUTOSAVE' ) && DOING_AUTOSAVE ) {
        return;
    }

    // Check permissions
    if ( ! current_user_can( 'edit_post', $post_id ) ) {
        return;
    }

    // Save
    if ( isset( $_POST['myplugin_meta'] ) ) {
        update_post_meta(
            $post_id,
            '_myplugin_meta',
            sanitize_text_field( $_POST['myplugin_meta'] )
        );
    }
}
```

---

## Dashboard Widget

```php
add_action( 'wp_dashboard_setup', 'myplugin_dashboard_widget' );

function myplugin_dashboard_widget() {
    wp_add_dashboard_widget(
        'myplugin_dashboard',
        __( 'My Plugin Stats', 'textdomain' ),
        'myplugin_dashboard_callback'
    );
}

function myplugin_dashboard_callback() {
    echo '<p>' . esc_html__( 'Dashboard widget content here.', 'textdomain' ) . '</p>';
}
```
