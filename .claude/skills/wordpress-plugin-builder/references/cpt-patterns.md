# Custom Post Type Patterns

Custom post types, taxonomies, and meta fields.

---

## Custom Post Type

### Basic Registration

```php
add_action( 'init', 'myplugin_register_post_types' );

function myplugin_register_post_types() {
    $labels = array(
        'name'                  => _x( 'Products', 'Post type general name', 'textdomain' ),
        'singular_name'         => _x( 'Product', 'Post type singular name', 'textdomain' ),
        'menu_name'             => _x( 'Products', 'Admin Menu text', 'textdomain' ),
        'add_new'               => __( 'Add New', 'textdomain' ),
        'add_new_item'          => __( 'Add New Product', 'textdomain' ),
        'edit_item'             => __( 'Edit Product', 'textdomain' ),
        'new_item'              => __( 'New Product', 'textdomain' ),
        'view_item'             => __( 'View Product', 'textdomain' ),
        'view_items'            => __( 'View Products', 'textdomain' ),
        'search_items'          => __( 'Search Products', 'textdomain' ),
        'not_found'             => __( 'No products found.', 'textdomain' ),
        'not_found_in_trash'    => __( 'No products found in Trash.', 'textdomain' ),
        'all_items'             => __( 'All Products', 'textdomain' ),
        'archives'              => __( 'Product Archives', 'textdomain' ),
        'filter_items_list'     => __( 'Filter products list', 'textdomain' ),
        'items_list_navigation' => __( 'Products list navigation', 'textdomain' ),
        'items_list'            => __( 'Products list', 'textdomain' ),
    );

    $args = array(
        'labels'             => $labels,
        'public'             => true,
        'publicly_queryable' => true,
        'show_ui'            => true,
        'show_in_menu'       => true,
        'show_in_rest'       => true,  // Enable Gutenberg
        'query_var'          => true,
        'rewrite'            => array( 'slug' => 'products' ),
        'capability_type'    => 'post',
        'has_archive'        => true,
        'hierarchical'       => false,
        'menu_position'      => 20,
        'menu_icon'          => 'dashicons-cart',
        'supports'           => array(
            'title',
            'editor',
            'author',
            'thumbnail',
            'excerpt',
            'comments',
            'custom-fields',
        ),
    );

    register_post_type( 'product', $args );
}
```

### Flush Rewrite Rules on Activation

```php
register_activation_hook( __FILE__, 'myplugin_activate' );

function myplugin_activate() {
    myplugin_register_post_types();
    flush_rewrite_rules();
}

register_deactivation_hook( __FILE__, 'myplugin_deactivate' );

function myplugin_deactivate() {
    flush_rewrite_rules();
}
```

---

## Custom Taxonomy

### Category-like (Hierarchical)

```php
add_action( 'init', 'myplugin_register_taxonomies' );

function myplugin_register_taxonomies() {
    $labels = array(
        'name'              => _x( 'Categories', 'taxonomy general name', 'textdomain' ),
        'singular_name'     => _x( 'Category', 'taxonomy singular name', 'textdomain' ),
        'search_items'      => __( 'Search Categories', 'textdomain' ),
        'all_items'         => __( 'All Categories', 'textdomain' ),
        'parent_item'       => __( 'Parent Category', 'textdomain' ),
        'parent_item_colon' => __( 'Parent Category:', 'textdomain' ),
        'edit_item'         => __( 'Edit Category', 'textdomain' ),
        'update_item'       => __( 'Update Category', 'textdomain' ),
        'add_new_item'      => __( 'Add New Category', 'textdomain' ),
        'new_item_name'     => __( 'New Category Name', 'textdomain' ),
        'menu_name'         => __( 'Categories', 'textdomain' ),
    );

    $args = array(
        'labels'            => $labels,
        'hierarchical'      => true,
        'public'            => true,
        'show_ui'           => true,
        'show_admin_column' => true,
        'show_in_rest'      => true,
        'query_var'         => true,
        'rewrite'           => array( 'slug' => 'product-category' ),
    );

    register_taxonomy( 'product_category', array( 'product' ), $args );
}
```

### Tag-like (Non-Hierarchical)

```php
$args = array(
    'labels'            => $labels,
    'hierarchical'      => false,  // Tag-like
    'public'            => true,
    'show_ui'           => true,
    'show_admin_column' => true,
    'show_in_rest'      => true,
    'query_var'         => true,
    'rewrite'           => array( 'slug' => 'product-tag' ),
);

register_taxonomy( 'product_tag', array( 'product' ), $args );
```

---

## Custom Meta Fields

### Register Meta for REST API

```php
add_action( 'init', 'myplugin_register_meta' );

function myplugin_register_meta() {
    register_post_meta( 'product', '_product_price', array(
        'type'              => 'number',
        'single'            => true,
        'show_in_rest'      => true,
        'sanitize_callback' => 'floatval',
        'auth_callback'     => function() {
            return current_user_can( 'edit_posts' );
        },
    ) );

    register_post_meta( 'product', '_product_sku', array(
        'type'              => 'string',
        'single'            => true,
        'show_in_rest'      => true,
        'sanitize_callback' => 'sanitize_text_field',
    ) );
}
```

### Meta Box for Custom Fields

```php
add_action( 'add_meta_boxes', 'myplugin_product_meta_boxes' );

function myplugin_product_meta_boxes() {
    add_meta_box(
        'product_details',
        __( 'Product Details', 'textdomain' ),
        'myplugin_product_details_callback',
        'product',
        'normal',
        'high'
    );
}

function myplugin_product_details_callback( $post ) {
    wp_nonce_field( 'myplugin_product_details', 'myplugin_product_nonce' );

    $price = get_post_meta( $post->ID, '_product_price', true );
    $sku = get_post_meta( $post->ID, '_product_sku', true );
    ?>
    <table class="form-table">
        <tr>
            <th><label for="product_price"><?php esc_html_e( 'Price', 'textdomain' ); ?></label></th>
            <td>
                <input type="number"
                       id="product_price"
                       name="product_price"
                       value="<?php echo esc_attr( $price ); ?>"
                       step="0.01"
                       min="0">
            </td>
        </tr>
        <tr>
            <th><label for="product_sku"><?php esc_html_e( 'SKU', 'textdomain' ); ?></label></th>
            <td>
                <input type="text"
                       id="product_sku"
                       name="product_sku"
                       value="<?php echo esc_attr( $sku ); ?>"
                       class="regular-text">
            </td>
        </tr>
    </table>
    <?php
}

add_action( 'save_post_product', 'myplugin_save_product_details' );

function myplugin_save_product_details( $post_id ) {
    if ( ! isset( $_POST['myplugin_product_nonce'] ) ||
         ! wp_verify_nonce( $_POST['myplugin_product_nonce'], 'myplugin_product_details' ) ) {
        return;
    }

    if ( defined( 'DOING_AUTOSAVE' ) && DOING_AUTOSAVE ) {
        return;
    }

    if ( ! current_user_can( 'edit_post', $post_id ) ) {
        return;
    }

    if ( isset( $_POST['product_price'] ) ) {
        update_post_meta( $post_id, '_product_price', floatval( $_POST['product_price'] ) );
    }

    if ( isset( $_POST['product_sku'] ) ) {
        update_post_meta( $post_id, '_product_sku', sanitize_text_field( $_POST['product_sku'] ) );
    }
}
```

---

## Admin Columns

### Add Custom Columns

```php
add_filter( 'manage_product_posts_columns', 'myplugin_product_columns' );

function myplugin_product_columns( $columns ) {
    $new_columns = array();

    foreach ( $columns as $key => $value ) {
        $new_columns[ $key ] = $value;

        // Add after title
        if ( $key === 'title' ) {
            $new_columns['product_price'] = __( 'Price', 'textdomain' );
            $new_columns['product_sku'] = __( 'SKU', 'textdomain' );
        }
    }

    return $new_columns;
}

add_action( 'manage_product_posts_custom_column', 'myplugin_product_column_content', 10, 2 );

function myplugin_product_column_content( $column, $post_id ) {
    switch ( $column ) {
        case 'product_price':
            $price = get_post_meta( $post_id, '_product_price', true );
            echo $price ? '$' . esc_html( number_format( $price, 2 ) ) : '—';
            break;

        case 'product_sku':
            $sku = get_post_meta( $post_id, '_product_sku', true );
            echo $sku ? esc_html( $sku ) : '—';
            break;
    }
}
```

### Sortable Columns

```php
add_filter( 'manage_edit-product_sortable_columns', 'myplugin_sortable_columns' );

function myplugin_sortable_columns( $columns ) {
    $columns['product_price'] = 'product_price';
    return $columns;
}

add_action( 'pre_get_posts', 'myplugin_sort_by_price' );

function myplugin_sort_by_price( $query ) {
    if ( ! is_admin() || ! $query->is_main_query() ) {
        return;
    }

    if ( $query->get( 'orderby' ) === 'product_price' ) {
        $query->set( 'meta_key', '_product_price' );
        $query->set( 'orderby', 'meta_value_num' );
    }
}
```

---

## Querying Custom Post Types

```php
// Basic query
$products = new WP_Query( array(
    'post_type'      => 'product',
    'posts_per_page' => 10,
) );

// With taxonomy
$products = new WP_Query( array(
    'post_type' => 'product',
    'tax_query' => array(
        array(
            'taxonomy' => 'product_category',
            'field'    => 'slug',
            'terms'    => 'featured',
        ),
    ),
) );

// With meta
$products = new WP_Query( array(
    'post_type'  => 'product',
    'meta_query' => array(
        array(
            'key'     => '_product_price',
            'value'   => 100,
            'compare' => '<=',
            'type'    => 'NUMERIC',
        ),
    ),
    'orderby'    => 'meta_value_num',
    'meta_key'   => '_product_price',
    'order'      => 'ASC',
) );

// Loop
if ( $products->have_posts() ) {
    while ( $products->have_posts() ) {
        $products->the_post();
        // Display
    }
    wp_reset_postdata();
}
```
