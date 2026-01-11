# Security Patterns

Complete security implementation for WordPress plugins.

## The Security Triad

1. **Sanitize on Input** - Clean data before saving
2. **Validate before Processing** - Confirm correct data type
3. **Escape on Output** - Protect when displaying

---

## Nonces (CSRF Protection)

### Form Nonces

```php
// In form HTML
<form method="post" action="">
    <?php wp_nonce_field( 'myplugin_save_settings', 'myplugin_nonce' ); ?>
    <!-- form fields -->
    <input type="submit" value="Save">
</form>

// Processing form
function myplugin_save_settings() {
    // Verify nonce
    if ( ! isset( $_POST['myplugin_nonce'] ) ||
         ! wp_verify_nonce( $_POST['myplugin_nonce'], 'myplugin_save_settings' ) ) {
        wp_die( 'Security check failed' );
    }

    // Verify capability
    if ( ! current_user_can( 'manage_options' ) ) {
        wp_die( 'Unauthorized access' );
    }

    // Safe to process
}
```

### URL Nonces

```php
// Create URL with nonce
$url = wp_nonce_url(
    admin_url( 'admin.php?page=myplugin&action=delete&id=' . $id ),
    'myplugin_delete_' . $id
);

// Verify URL nonce
if ( ! wp_verify_nonce( $_GET['_wpnonce'], 'myplugin_delete_' . $id ) ) {
    wp_die( 'Invalid request' );
}
```

### AJAX Nonces

```php
// Localize script with nonce
wp_localize_script( 'myplugin-script', 'myplugin', array(
    'ajax_url' => admin_url( 'admin-ajax.php' ),
    'nonce'    => wp_create_nonce( 'myplugin_ajax' ),
) );

// JavaScript
jQuery.post( myplugin.ajax_url, {
    action: 'myplugin_action',
    nonce: myplugin.nonce,
    data: myData
});

// PHP handler
add_action( 'wp_ajax_myplugin_action', 'myplugin_ajax_handler' );
function myplugin_ajax_handler() {
    check_ajax_referer( 'myplugin_ajax', 'nonce' );

    // Process request
    wp_send_json_success( $result );
}
```

---

## Sanitization Functions

### Text Input

```php
// Single line text
$title = sanitize_text_field( $_POST['title'] );

// Textarea (preserves line breaks)
$content = sanitize_textarea_field( $_POST['content'] );

// HTML content (allows safe tags)
$html = wp_kses_post( $_POST['html_content'] );

// Specific HTML tags allowed
$allowed_tags = array(
    'a' => array( 'href' => array(), 'title' => array() ),
    'br' => array(),
    'em' => array(),
    'strong' => array(),
);
$clean = wp_kses( $_POST['content'], $allowed_tags );
```

### Specific Types

```php
// Email
$email = sanitize_email( $_POST['email'] );

// URL (for display)
$url = esc_url( $_POST['url'] );

// URL (for database)
$url = esc_url_raw( $_POST['url'] );

// Filename
$file = sanitize_file_name( $_POST['filename'] );

// Slug
$slug = sanitize_title( $_POST['slug'] );

// CSS class
$class = sanitize_html_class( $_POST['class'] );

// Integer (positive)
$id = absint( $_POST['id'] );

// Integer (can be negative)
$number = intval( $_POST['number'] );

// Float
$price = floatval( $_POST['price'] );

// Boolean
$enabled = isset( $_POST['enabled'] ) ? true : false;
// Or
$enabled = rest_sanitize_boolean( $_POST['enabled'] );
```

### Arrays

```php
// Sanitize array of text
$items = array_map( 'sanitize_text_field', $_POST['items'] );

// Sanitize array of integers
$ids = array_map( 'absint', $_POST['ids'] );

// Recursive sanitization
function myplugin_sanitize_array( $array ) {
    foreach ( $array as $key => &$value ) {
        if ( is_array( $value ) ) {
            $value = myplugin_sanitize_array( $value );
        } else {
            $value = sanitize_text_field( $value );
        }
    }
    return $array;
}
```

---

## Output Escaping

### HTML Context

```php
// Plain text in HTML
echo '<p>' . esc_html( $user_input ) . '</p>';

// In HTML attributes
echo '<input type="text" value="' . esc_attr( $value ) . '">';

// URLs
echo '<a href="' . esc_url( $link ) . '">Link</a>';

// Textarea content
echo '<textarea>' . esc_textarea( $content ) . '</textarea>';

// JavaScript in HTML
echo '<script>var data = ' . wp_json_encode( $data ) . ';</script>';

// Allow safe HTML (post content level)
echo wp_kses_post( $html_content );
```

### Translation with Escaping

```php
// Escaped translated string
echo esc_html__( 'Hello World', 'textdomain' );

// Escaped with printf
printf(
    /* translators: %s: user name */
    esc_html__( 'Hello, %s!', 'textdomain' ),
    esc_html( $user_name )
);

// Escaped attribute
echo '<input placeholder="' . esc_attr__( 'Enter text', 'textdomain' ) . '">';
```

---

## Database Security

### Always Use prepare()

```php
global $wpdb;

// SELECT with user input
$results = $wpdb->get_results(
    $wpdb->prepare(
        "SELECT * FROM {$wpdb->prefix}mytable WHERE user_id = %d AND status = %s",
        $user_id,
        $status
    )
);

// INSERT
$wpdb->insert(
    $wpdb->prefix . 'mytable',
    array(
        'user_id' => $user_id,
        'title'   => $title,
        'created' => current_time( 'mysql' ),
    ),
    array( '%d', '%s', '%s' )
);

// UPDATE
$wpdb->update(
    $wpdb->prefix . 'mytable',
    array( 'title' => $new_title ),
    array( 'id' => $id ),
    array( '%s' ),
    array( '%d' )
);

// DELETE
$wpdb->delete(
    $wpdb->prefix . 'mytable',
    array( 'id' => $id ),
    array( '%d' )
);
```

### Placeholders

| Placeholder | Type |
|-------------|------|
| `%d` | Integer |
| `%f` | Float |
| `%s` | String |

---

## Capability Checks

### Common Capabilities

| Capability | Who Has It |
|------------|------------|
| `manage_options` | Administrators |
| `edit_posts` | Authors, Editors, Admins |
| `publish_posts` | Authors, Editors, Admins |
| `edit_others_posts` | Editors, Admins |
| `upload_files` | Authors and above |
| `moderate_comments` | Editors, Admins |

### Usage

```php
// Check before action
if ( ! current_user_can( 'manage_options' ) ) {
    wp_die( __( 'You do not have permission to access this page.', 'textdomain' ) );
}

// Check for specific post
if ( ! current_user_can( 'edit_post', $post_id ) ) {
    wp_die( __( 'You cannot edit this post.', 'textdomain' ) );
}

// In REST API
'permission_callback' => function() {
    return current_user_can( 'manage_options' );
}
```

---

## File Upload Security

```php
function myplugin_handle_upload( $file ) {
    // Check for upload errors
    if ( $file['error'] !== UPLOAD_ERR_OK ) {
        return new WP_Error( 'upload_error', 'Upload failed' );
    }

    // Validate file type
    $allowed_types = array( 'image/jpeg', 'image/png', 'image/gif' );
    $finfo = finfo_open( FILEINFO_MIME_TYPE );
    $mime = finfo_file( $finfo, $file['tmp_name'] );
    finfo_close( $finfo );

    if ( ! in_array( $mime, $allowed_types, true ) ) {
        return new WP_Error( 'invalid_type', 'File type not allowed' );
    }

    // Use WordPress upload handler
    require_once ABSPATH . 'wp-admin/includes/file.php';

    $upload = wp_handle_upload( $file, array( 'test_form' => false ) );

    if ( isset( $upload['error'] ) ) {
        return new WP_Error( 'upload_error', $upload['error'] );
    }

    return $upload;
}
```

---

## Security Checklist

Before releasing any plugin:

- [ ] All form submissions have nonce fields
- [ ] All form handlers verify nonces
- [ ] All admin actions check `current_user_can()`
- [ ] All user input is sanitized
- [ ] All output is escaped
- [ ] All SQL queries use `$wpdb->prepare()`
- [ ] All AJAX handlers use `check_ajax_referer()`
- [ ] All REST endpoints have `permission_callback`
- [ ] No direct file access (ABSPATH check at top)
- [ ] Debug mode disabled in production
