# Gutenberg Block Patterns

Custom block development with React.

---

## Block Structure

```
src/blocks/my-block/
├── block.json          # Block metadata
├── index.js            # Block registration
├── edit.js             # Editor component
├── save.js             # Frontend output
├── editor.scss         # Editor styles
└── style.scss          # Frontend styles
```

---

## block.json

```json
{
    "$schema": "https://schemas.wp.org/trunk/block.json",
    "apiVersion": 3,
    "name": "myplugin/my-block",
    "version": "1.0.0",
    "title": "My Block",
    "category": "widgets",
    "icon": "smiley",
    "description": "A custom block for my plugin.",
    "keywords": [ "custom", "example" ],
    "supports": {
        "html": false,
        "align": [ "wide", "full" ],
        "color": {
            "background": true,
            "text": true
        },
        "typography": {
            "fontSize": true
        }
    },
    "attributes": {
        "title": {
            "type": "string",
            "default": ""
        },
        "content": {
            "type": "string",
            "default": ""
        },
        "showButton": {
            "type": "boolean",
            "default": true
        },
        "buttonText": {
            "type": "string",
            "default": "Click Me"
        }
    },
    "textdomain": "myplugin",
    "editorScript": "file:./index.js",
    "editorStyle": "file:./editor.css",
    "style": "file:./style.css"
}
```

---

## index.js

```javascript
import { registerBlockType } from '@wordpress/blocks';
import './editor.scss';
import './style.scss';
import Edit from './edit';
import save from './save';
import metadata from './block.json';

registerBlockType( metadata.name, {
    edit: Edit,
    save,
} );
```

---

## edit.js

```javascript
import { __ } from '@wordpress/i18n';
import {
    useBlockProps,
    RichText,
    InspectorControls,
} from '@wordpress/block-editor';
import {
    PanelBody,
    ToggleControl,
    TextControl,
} from '@wordpress/components';

export default function Edit( { attributes, setAttributes } ) {
    const { title, content, showButton, buttonText } = attributes;
    const blockProps = useBlockProps();

    return (
        <>
            <InspectorControls>
                <PanelBody title={ __( 'Settings', 'myplugin' ) }>
                    <ToggleControl
                        label={ __( 'Show Button', 'myplugin' ) }
                        checked={ showButton }
                        onChange={ ( value ) =>
                            setAttributes( { showButton: value } )
                        }
                    />
                    { showButton && (
                        <TextControl
                            label={ __( 'Button Text', 'myplugin' ) }
                            value={ buttonText }
                            onChange={ ( value ) =>
                                setAttributes( { buttonText: value } )
                            }
                        />
                    ) }
                </PanelBody>
            </InspectorControls>

            <div { ...blockProps }>
                <RichText
                    tagName="h2"
                    placeholder={ __( 'Enter title...', 'myplugin' ) }
                    value={ title }
                    onChange={ ( value ) => setAttributes( { title: value } ) }
                />
                <RichText
                    tagName="p"
                    placeholder={ __( 'Enter content...', 'myplugin' ) }
                    value={ content }
                    onChange={ ( value ) => setAttributes( { content: value } ) }
                />
                { showButton && (
                    <button className="wp-block-myplugin-my-block__button">
                        { buttonText }
                    </button>
                ) }
            </div>
        </>
    );
}
```

---

## save.js

```javascript
import { useBlockProps, RichText } from '@wordpress/block-editor';

export default function save( { attributes } ) {
    const { title, content, showButton, buttonText } = attributes;
    const blockProps = useBlockProps.save();

    return (
        <div { ...blockProps }>
            <RichText.Content tagName="h2" value={ title } />
            <RichText.Content tagName="p" value={ content } />
            { showButton && (
                <button className="wp-block-myplugin-my-block__button">
                    { buttonText }
                </button>
            ) }
        </div>
    );
}
```

---

## Dynamic Block (Server-Side Render)

For blocks that need PHP rendering:

### block.json

```json
{
    "name": "myplugin/dynamic-block",
    "render": "file:./render.php"
}
```

### render.php

```php
<?php
/**
 * @var array    $attributes Block attributes.
 * @var string   $content    Block content.
 * @var WP_Block $block      Block instance.
 */

$title = $attributes['title'] ?? '';
$wrapper_attributes = get_block_wrapper_attributes();
?>

<div <?php echo $wrapper_attributes; ?>>
    <h2><?php echo esc_html( $title ); ?></h2>
    <?php
    // Dynamic content
    $posts = get_posts( array( 'posts_per_page' => 3 ) );
    foreach ( $posts as $post ) {
        echo '<p>' . esc_html( $post->post_title ) . '</p>';
    }
    ?>
</div>
```

---

## Common Components

### RichText

```javascript
import { RichText } from '@wordpress/block-editor';

<RichText
    tagName="p"
    value={ content }
    onChange={ ( value ) => setAttributes( { content: value } ) }
    placeholder={ __( 'Enter text...', 'myplugin' ) }
    allowedFormats={ [ 'core/bold', 'core/italic', 'core/link' ] }
/>
```

### MediaUpload

```javascript
import { MediaUpload, MediaUploadCheck } from '@wordpress/block-editor';
import { Button } from '@wordpress/components';

<MediaUploadCheck>
    <MediaUpload
        onSelect={ ( media ) => setAttributes( { imageId: media.id, imageUrl: media.url } ) }
        allowedTypes={ [ 'image' ] }
        value={ imageId }
        render={ ( { open } ) => (
            <Button onClick={ open } variant="secondary">
                { imageUrl ? __( 'Replace Image', 'myplugin' ) : __( 'Select Image', 'myplugin' ) }
            </Button>
        ) }
    />
</MediaUploadCheck>
```

### ColorPalette

```javascript
import { InspectorControls, PanelColorSettings } from '@wordpress/block-editor';

<InspectorControls>
    <PanelColorSettings
        title={ __( 'Color Settings', 'myplugin' ) }
        colorSettings={ [
            {
                value: backgroundColor,
                onChange: ( value ) => setAttributes( { backgroundColor: value } ),
                label: __( 'Background Color', 'myplugin' ),
            },
        ] }
    />
</InspectorControls>
```

### InnerBlocks

```javascript
import { InnerBlocks, useBlockProps } from '@wordpress/block-editor';

// Edit
export default function Edit() {
    const blockProps = useBlockProps();
    return (
        <div { ...blockProps }>
            <InnerBlocks
                allowedBlocks={ [ 'core/paragraph', 'core/heading' ] }
                template={ [
                    [ 'core/heading', { placeholder: 'Title' } ],
                    [ 'core/paragraph', { placeholder: 'Content' } ],
                ] }
            />
        </div>
    );
}

// Save
export default function save() {
    const blockProps = useBlockProps.save();
    return (
        <div { ...blockProps }>
            <InnerBlocks.Content />
        </div>
    );
}
```

---

## Build Setup

### package.json

```json
{
    "name": "myplugin-blocks",
    "version": "1.0.0",
    "scripts": {
        "build": "wp-scripts build",
        "start": "wp-scripts start",
        "lint:js": "wp-scripts lint-js",
        "lint:css": "wp-scripts lint-style"
    },
    "devDependencies": {
        "@wordpress/scripts": "^27.0.0"
    }
}
```

### webpack.config.js (optional customization)

```javascript
const defaultConfig = require( '@wordpress/scripts/config/webpack.config' );

module.exports = {
    ...defaultConfig,
    entry: {
        'my-block': './src/blocks/my-block/index.js',
        'another-block': './src/blocks/another-block/index.js',
    },
};
```

---

## Register Blocks in PHP

```php
add_action( 'init', 'myplugin_register_blocks' );

function myplugin_register_blocks() {
    // Auto-register from block.json
    register_block_type( __DIR__ . '/build/blocks/my-block' );

    // Or manually
    register_block_type( 'myplugin/my-block', array(
        'editor_script' => 'myplugin-block-editor',
        'editor_style'  => 'myplugin-block-editor-style',
        'style'         => 'myplugin-block-style',
    ) );
}
```

---

## Block Variations

```javascript
import { registerBlockVariation } from '@wordpress/blocks';

registerBlockVariation( 'core/group', {
    name: 'myplugin-card',
    title: __( 'Card', 'myplugin' ),
    description: __( 'A styled card container.', 'myplugin' ),
    attributes: {
        className: 'myplugin-card',
    },
    innerBlocks: [
        [ 'core/heading', { level: 3 } ],
        [ 'core/paragraph' ],
    ],
    scope: [ 'inserter' ],
} );
```

---

## Block Styles

```javascript
import { registerBlockStyle } from '@wordpress/blocks';

registerBlockStyle( 'core/quote', {
    name: 'fancy-quote',
    label: __( 'Fancy Quote', 'myplugin' ),
} );
```

```css
/* style.scss */
.is-style-fancy-quote {
    border-left: 4px solid #0073aa;
    padding-left: 1em;
    font-style: italic;
}
```
