# WordPress Theme Development

**Комплексний гайд темрозробки: структура, functions.php, темплейти, theme.json.**

---

## 🚀 Quick Start (20 seconds)

```php
// functions.php
add_action('after_setup_theme', function() {
	add_theme_support('title-tag');
	add_theme_support('post-thumbnails');
	register_nav_menus(['primary' => 'Primary Menu']);
});

add_action('wp_enqueue_scripts', function() {
	wp_enqueue_style('my-style', get_stylesheet_uri());
});
```

---

## 😛 Theme Structure

```
theme-name/
├── style.css
├── functions.php
├── index.php
├── single.php
├── page.php
├── archive.php
├── 404.php
├── header.php
├── footer.php
├── sidebar.php
├── template-parts/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
└── theme.json
```

---

## 📋 Template Hierarchy

WordPress пошукує шаблони в цьому порядку:

### Один пост
1. `single-{post-type}-{slug}.php`
2. `single-{post-type}.php`
3. `single.php`
4. `index.php`

### Сторінка
1. `page-{slug}.php`
2. `page.php`
3. `singular.php`
4. `index.php`

### Архів
1. `archive-{post-type}.php`
2. `archive.php`
3. `index.php`

---

## 📐 style.css Header

```css
/*
Theme Name:        My Theme
Theme URI:         https://example.com
Author:            Your Name
Author URI:        https://example.com
Description:       Beautiful WordPress theme
Version:           1.0.0
Requires at least: 6.0
Requires PHP:      7.4
License:           GPL v2 or later
License URI:       https://www.gnu.org/licenses/gpl-2.0.html
Text Domain:       my-theme
Domain Path:       /languages
*/
```

---

## 📃 functions.php Setup

```php
<?php
define('THEME_VERSION', '1.0.0');
define('THEME_DIR', get_template_directory());
define('THEME_URI', get_template_directory_uri());

// Theme setup
add_action('after_setup_theme', function() {
	load_theme_textdomain('my-theme', THEME_DIR . '/languages');
	
	add_theme_support('automatic-feed-links');
	add_theme_support('title-tag');
	add_theme_support('post-thumbnails');
	add_theme_support('html5', ['search-form', 'comment-form', 'comment-list']);
	add_theme_support('custom-logo', ['flex-width' => true, 'flex-height' => true]);
	add_theme_support('editor-styles');
	
	register_nav_menus([
		'primary' => __('Primary Menu', 'my-theme'),
		'footer' => __('Footer Menu', 'my-theme'),
	]);
});

// Widgets
add_action('widgets_init', function() {
	register_sidebar([
		'name' => __('Sidebar', 'my-theme'),
		'id' => 'sidebar-1',
		'before_widget' => '<section id="%1$s" class="widget %2$s">',
		'after_widget' => '</section>',
		'before_title' => '<h2 class="widget-title">',
		'after_title' => '</h2>',
	]);
});

// Scripts & Styles
add_action('wp_enqueue_scripts', function() {
	wp_enqueue_style('my-theme-style', get_stylesheet_uri(), [], THEME_VERSION);
	wp_enqueue_script('my-theme-script', THEME_URI . '/assets/js/main.js', ['jquery'], THEME_VERSION, true);
});
```

---

## 👻 Template Tags

```php
// Header/Footer
get_header();
get_footer();
get_sidebar();

// Template parts
get_template_part('template-parts/content', 'post');

// The Loop
if (have_posts()):
	while (have_posts()):
		the_post();
		the_title('<h1>', '</h1>');
		the_content();
	endwhile;
	the_posts_pagination();
endif;

// Navigation
wp_nav_menu(['theme_location' => 'primary', 'container_class' => 'navigation']);

// Post data
the_permalink();
the_post_thumbnail('large');
the_date();
the_author();
the_category(', ');
the_tags('Tags: ');
```

---

## 📊 Stats

| Метрика | Значення |
|---------|----------|
| **Theme hooks** | 10+ |
| **Template tags** | 15+ |
| **Widget areas** | 2+ |
| **Menu locations** | 2+ |

---

**Версія:** 1.0 Theme Development  
**Дата:** 11 січня 2026  
**Статус:** ✅ 100% готово
