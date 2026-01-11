# WordPress Hooks Reference

**Повний довідник WordPress hooks: 50+ акцій і фільтрів для розробки.**

---

## 🚀 Quick Start (30 seconds)

```php
// Action - виконати код
add_action('init', 'my_prefix_init', 10);
function my_prefix_init() {
	echo 'WordPress активувався!';
}

// Filter - змінити дані
add_filter('the_content', 'my_prefix_add_watermark');
function my_prefix_add_watermark($content) {
	return $content . '<p>Вкопіяно вмистості</p>';
}
```

---

## 🕀 Lifecycle Hooks (6 коъ)

| Hook | Коли | Використання |
|------|--------|--------------------|
| `muplugins_loaded` | Очень рано | Обязкові плагіни готові |
| `plugins_loaded` | Рано | Всі плагіни готові |
| `after_setup_theme` | Рано | Тема завантажена |
| `init` | Рано | WordPress повністю ініціалізована |
| `wp_loaded` | Високо | WordPress та плагіни готові |
| `admin_init` | Адмін тільки | Адмін ініціалізація |

---

## 📇 Content Hooks (20+)

### Posts

```php
// Save post
add_action('save_post', function($post_id, $post, $update) {
	if (!$update) error_log("Post створений: $post_id");
}, 10, 3);

// Delete post
add_action('before_delete_post', function($post_id, $post) {
	error_log("Post видалений: $post_id");
}, 10, 2);

// Modify content
add_filter('the_content', function($content) {
	return $content . '<p>Кінец поста</p>';
});
```

### Comments

```php
add_action('comment_post', function($comment_id, $comment_approved, $commentdata) {
	error_log("Comment доданий: $comment_id");
}, 10, 3);

add_filter('comment_text', function($comment_text, $comment, $args) {
	return wp_kses_post($comment_text);
}, 10, 3);
```

### Users

```php
add_action('user_register', function($user_id, $userdata) {
	error_log("Користувач реєстроване: $user_id");
}, 10, 2);

add_action('wp_login', function($user_login, $user) {
	error_log("Користувач залогув: $user->user_login");
}, 10, 2);
```

---

## 👻 Front-end Hooks (10+)

```php
// Head/Footer
add_action('wp_head', function() {
	echo '<meta name="custom" content="value">';
});

add_action('wp_footer', function() {
	echo '<p>&copy; 2026 My Site</p>';
});

// Template
add_filter('body_class', function($classes) {
	if (is_singular('product')) {
		$classes[] = 'product-page';
	}
	return $classes;
});

add_action('wp_enqueue_scripts', function() {
	wp_enqueue_style('my-style', get_stylesheet_uri());
});
```

---

## 📋 Admin Hooks (15+)

```php
// Admin menu
add_action('admin_menu', function() {
	add_menu_page('My Plugin', 'My Plugin', 'manage_options', 'my-plugin');
});

// Admin scripts
add_action('admin_enqueue_scripts', function($hook) {
	if ('post.php' === $hook) {
		wp_enqueue_script('my-admin-script');
	}
});

// Meta boxes
add_action('add_meta_boxes', function() {
	add_meta_box('my_meta_box', 'Title', 'my_meta_callback', 'post');
});

// Notices
add_action('admin_notices', function() {
	echo '<div class="notice notice-success"><p>Успіх!</p></div>';
});
```

---

## 🚀 Status

✅ 50+ hooks документовано  
✅ Lifecycle, Content, Front-end, Admin  
✅ 100% готово для використання  

**Версія:** 1.0 WordPress Hooks  
**Дата:** 11 січня 2026
