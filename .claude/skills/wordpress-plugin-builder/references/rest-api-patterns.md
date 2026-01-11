# REST API Patterns

Custom REST endpoints and API integration.

---

## Registering Routes

### Basic Endpoint

```php
add_action( 'rest_api_init', 'myplugin_register_routes' );

function myplugin_register_routes() {
    register_rest_route( 'myplugin/v1', '/items', array(
        'methods'             => WP_REST_Server::READABLE,  // GET
        'callback'            => 'myplugin_get_items',
        'permission_callback' => '__return_true',           // Public
    ) );
}

function myplugin_get_items( WP_REST_Request $request ) {
    $items = array(
        array( 'id' => 1, 'name' => 'Item 1' ),
        array( 'id' => 2, 'name' => 'Item 2' ),
    );

    return rest_ensure_response( $items );
}
```

### CRUD Endpoints

```php
add_action( 'rest_api_init', 'myplugin_register_crud_routes' );

function myplugin_register_crud_routes() {
    $namespace = 'myplugin/v1';

    // GET /items - List all
    register_rest_route( $namespace, '/items', array(
        'methods'             => WP_REST_Server::READABLE,
        'callback'            => 'myplugin_get_items',
        'permission_callback' => '__return_true',
    ) );

    // GET /items/{id} - Get one
    register_rest_route( $namespace, '/items/(?P<id>\d+)', array(
        'methods'             => WP_REST_Server::READABLE,
        'callback'            => 'myplugin_get_item',
        'permission_callback' => '__return_true',
        'args'                => array(
            'id' => array(
                'required'          => true,
                'validate_callback' => function( $param ) {
                    return is_numeric( $param );
                },
            ),
        ),
    ) );

    // POST /items - Create
    register_rest_route( $namespace, '/items', array(
        'methods'             => WP_REST_Server::CREATABLE,
        'callback'            => 'myplugin_create_item',
        'permission_callback' => 'myplugin_can_manage_items',
        'args'                => myplugin_get_item_args(),
    ) );

    // PUT /items/{id} - Update
    register_rest_route( $namespace, '/items/(?P<id>\d+)', array(
        'methods'             => WP_REST_Server::EDITABLE,
        'callback'            => 'myplugin_update_item',
        'permission_callback' => 'myplugin_can_manage_items',
        'args'                => myplugin_get_item_args(),
    ) );

    // DELETE /items/{id} - Delete
    register_rest_route( $namespace, '/items/(?P<id>\d+)', array(
        'methods'             => WP_REST_Server::DELETABLE,
        'callback'            => 'myplugin_delete_item',
        'permission_callback' => 'myplugin_can_manage_items',
    ) );
}

// Permission callback
function myplugin_can_manage_items() {
    return current_user_can( 'manage_options' );
}

// Argument schema
function myplugin_get_item_args() {
    return array(
        'name' => array(
            'required'          => true,
            'type'              => 'string',
            'sanitize_callback' => 'sanitize_text_field',
            'validate_callback' => function( $param ) {
                return ! empty( $param );
            },
        ),
        'description' => array(
            'type'              => 'string',
            'sanitize_callback' => 'sanitize_textarea_field',
            'default'           => '',
        ),
        'status' => array(
            'type'              => 'string',
            'enum'              => array( 'active', 'inactive' ),
            'default'           => 'active',
        ),
    );
}
```

---

## Callback Functions

### GET Item

```php
function myplugin_get_item( WP_REST_Request $request ) {
    $id = $request->get_param( 'id' );

    global $wpdb;
    $item = $wpdb->get_row(
        $wpdb->prepare(
            "SELECT * FROM {$wpdb->prefix}myplugin_items WHERE id = %d",
            $id
        )
    );

    if ( ! $item ) {
        return new WP_Error(
            'not_found',
            __( 'Item not found.', 'textdomain' ),
            array( 'status' => 404 )
        );
    }

    return rest_ensure_response( $item );
}
```

### POST Create

```php
function myplugin_create_item( WP_REST_Request $request ) {
    $name = $request->get_param( 'name' );
    $description = $request->get_param( 'description' );
    $status = $request->get_param( 'status' );

    global $wpdb;
    $result = $wpdb->insert(
        $wpdb->prefix . 'myplugin_items',
        array(
            'name'        => $name,
            'description' => $description,
            'status'      => $status,
            'created_at'  => current_time( 'mysql' ),
        ),
        array( '%s', '%s', '%s', '%s' )
    );

    if ( ! $result ) {
        return new WP_Error(
            'create_failed',
            __( 'Failed to create item.', 'textdomain' ),
            array( 'status' => 500 )
        );
    }

    $item = $wpdb->get_row(
        $wpdb->prepare(
            "SELECT * FROM {$wpdb->prefix}myplugin_items WHERE id = %d",
            $wpdb->insert_id
        )
    );

    return rest_ensure_response( $item );
}
```

### PUT Update

```php
function myplugin_update_item( WP_REST_Request $request ) {
    $id = $request->get_param( 'id' );

    global $wpdb;

    // Check exists
    $exists = $wpdb->get_var(
        $wpdb->prepare(
            "SELECT id FROM {$wpdb->prefix}myplugin_items WHERE id = %d",
            $id
        )
    );

    if ( ! $exists ) {
        return new WP_Error(
            'not_found',
            __( 'Item not found.', 'textdomain' ),
            array( 'status' => 404 )
        );
    }

    // Update
    $data = array();
    $format = array();

    if ( $request->has_param( 'name' ) ) {
        $data['name'] = $request->get_param( 'name' );
        $format[] = '%s';
    }

    if ( $request->has_param( 'description' ) ) {
        $data['description'] = $request->get_param( 'description' );
        $format[] = '%s';
    }

    if ( $request->has_param( 'status' ) ) {
        $data['status'] = $request->get_param( 'status' );
        $format[] = '%s';
    }

    if ( empty( $data ) ) {
        return new WP_Error(
            'no_data',
            __( 'No data to update.', 'textdomain' ),
            array( 'status' => 400 )
        );
    }

    $wpdb->update(
        $wpdb->prefix . 'myplugin_items',
        $data,
        array( 'id' => $id ),
        $format,
        array( '%d' )
    );

    $item = $wpdb->get_row(
        $wpdb->prepare(
            "SELECT * FROM {$wpdb->prefix}myplugin_items WHERE id = %d",
            $id
        )
    );

    return rest_ensure_response( $item );
}
```

### DELETE

```php
function myplugin_delete_item( WP_REST_Request $request ) {
    $id = $request->get_param( 'id' );

    global $wpdb;

    $deleted = $wpdb->delete(
        $wpdb->prefix . 'myplugin_items',
        array( 'id' => $id ),
        array( '%d' )
    );

    if ( ! $deleted ) {
        return new WP_Error(
            'delete_failed',
            __( 'Failed to delete item.', 'textdomain' ),
            array( 'status' => 500 )
        );
    }

    return rest_ensure_response( array(
        'deleted' => true,
        'id'      => $id,
    ) );
}
```

---

## Authentication

### Cookie Authentication (Built-in)

For logged-in users making requests from the same site:

```javascript
// JavaScript
fetch( '/wp-json/myplugin/v1/items', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'X-WP-Nonce': wpApiSettings.nonce
    },
    body: JSON.stringify( data ),
    credentials: 'same-origin'
});
```

```php
// Enqueue with nonce
wp_localize_script( 'myplugin-script', 'wpApiSettings', array(
    'root'  => esc_url_raw( rest_url() ),
    'nonce' => wp_create_nonce( 'wp_rest' ),
) );
```

### Application Passwords

For external applications (WordPress 5.6+):

```php
// User creates application password in profile
// External app uses Basic Auth
$response = wp_remote_get( 'https://site.com/wp-json/myplugin/v1/items', array(
    'headers' => array(
        'Authorization' => 'Basic ' . base64_encode( 'username:application_password' ),
    ),
) );
```

---

## Error Handling

```php
function myplugin_api_callback( WP_REST_Request $request ) {
    // Validation error
    if ( empty( $request->get_param( 'required_field' ) ) ) {
        return new WP_Error(
            'missing_field',
            __( 'Required field is missing.', 'textdomain' ),
            array( 'status' => 400 )
        );
    }

    // Not found
    if ( ! $item ) {
        return new WP_Error(
            'not_found',
            __( 'Resource not found.', 'textdomain' ),
            array( 'status' => 404 )
        );
    }

    // Server error
    if ( $operation_failed ) {
        return new WP_Error(
            'server_error',
            __( 'An error occurred.', 'textdomain' ),
            array( 'status' => 500 )
        );
    }

    return rest_ensure_response( $data );
}
```

---

## Schema Definition

```php
register_rest_route( $namespace, '/items', array(
    'methods'             => WP_REST_Server::READABLE,
    'callback'            => 'myplugin_get_items',
    'permission_callback' => '__return_true',
    'schema'              => 'myplugin_get_item_schema',
) );

function myplugin_get_item_schema() {
    return array(
        '$schema'    => 'http://json-schema.org/draft-04/schema#',
        'title'      => 'item',
        'type'       => 'object',
        'properties' => array(
            'id' => array(
                'description' => __( 'Unique identifier.', 'textdomain' ),
                'type'        => 'integer',
                'readonly'    => true,
            ),
            'name' => array(
                'description' => __( 'Item name.', 'textdomain' ),
                'type'        => 'string',
                'required'    => true,
            ),
            'status' => array(
                'description' => __( 'Item status.', 'textdomain' ),
                'type'        => 'string',
                'enum'        => array( 'active', 'inactive' ),
            ),
        ),
    );
}
```

---

## Extending Existing Endpoints

### Add Fields to Posts

```php
add_action( 'rest_api_init', 'myplugin_register_rest_fields' );

function myplugin_register_rest_fields() {
    register_rest_field( 'post', 'myplugin_views', array(
        'get_callback'    => function( $post ) {
            return get_post_meta( $post['id'], '_myplugin_views', true );
        },
        'update_callback' => function( $value, $post ) {
            update_post_meta( $post->ID, '_myplugin_views', absint( $value ) );
        },
        'schema'          => array(
            'type'        => 'integer',
            'description' => __( 'View count.', 'textdomain' ),
        ),
    ) );
}
```
