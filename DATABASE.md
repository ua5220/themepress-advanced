# WordPress Database Operations

**Повний довідник по $wpdb, безпечним запитам, користувацьким таблицям і оптимізації.**

---

## 🚀 Quick Start (20 seconds)

```php
global $wpdb;

// Безпечний запит з prepare()
$posts = $wpdb->get_results(
	$wpdb->prepare(
		"SELECT * FROM {$wpdb->posts} WHERE post_author = %d AND post_status = %s",
		$author_id,
		'publish'
	)
);

// Вставити дані
$wpdb->insert(
	$wpdb->posts,
	['post_title' => 'Title', 'post_content' => 'Content'],
	['%s', '%s']
);
```

---

## 📋 $wpdb Global Object

### Таблиці WordPress (11 основних)

| Таблиця | Назва | Використання |
|---------|-------|---------------|
| `posts` | `wp_posts` | Posts, pages, attachments |
| `postmeta` | `wp_postmeta` | Post metadata |
| `users` | `wp_users` | User accounts |
| `usermeta` | `wp_usermeta` | User metadata |
| `options` | `wp_options` | Site settings |
| `terms` | `wp_terms` | Category, tag terms |
| `term_taxonomy` | `wp_term_taxonomy` | Term type mapping |
| `term_relationships` | `wp_term_relationships` | Post-term connections |
| `comments` | `wp_comments` | Post comments |
| `commentmeta` | `wp_commentmeta` | Comment metadata |
| `links` | `wp_links` | Blogroll links |

### Доступ до таблиць

```php
global $wpdb;

// Префікс (зазвичай 'wp_')
echo $wpdb->prefix; // 'wp_' або custom

// Готові властивості
$wpdb->posts;           // wp_posts
$wpdb->postmeta;        // wp_postmeta
$wpdb->users;           // wp_users
$wpdb->usermeta;        // wp_usermeta
$wpdb->options;         // wp_options
$wpdb->terms;           // wp_terms
$wpdb->term_taxonomy;   // wp_term_taxonomy
$wpdb->term_relationships; // wp_term_relationships
$wpdb->comments;        // wp_comments
$wpdb->commentmeta;     // wp_commentmeta
$wpdb->prefix . 'custom_table'; // wp_custom_table
```

---

## 🔐 Безпечні запити з prepare()

### ЗАВЖДИ використовуйте prepare()!

```php
// ❌ НЕБЕЗПЕЧНО - SQL Injection
$posts = $wpdb->get_results(
	"SELECT * FROM {$wpdb->posts} WHERE ID = " . $_GET['id']
);

// ✅ БЕЗПЕЧНО - prepare() захищає
$posts = $wpdb->get_results(
	$wpdb->prepare(
		"SELECT * FROM {$wpdb->posts} WHERE ID = %d",
		$_GET['id']
	)
);
```

### Плейсхолдери

| Плейсхолдер | Тип | Приклад |
|-------------|-----|----------|
| `%d` | integer | `ID = %d` (5) |
| `%f` | float | `price = %f` (19.99) |
| `%s` | string | `title = %s` ('Hello') |
| `%i` | identifier | Column/table names (WP 6.2+) |

### Метод get_var() - Одне значення

```php
// Отримати одне значення
$post_title = $wpdb->get_var(
	$wpdb->prepare(
		"SELECT post_title FROM {$wpdb->posts} WHERE ID = %d",
		$post_id
	)
);
echo $post_title; // string або NULL
```

### Метод get_row() - Один рядок

```php
// Один рядок як об'єкт (за замовчуванням)
$post = $wpdb->get_row(
	$wpdb->prepare(
		"SELECT * FROM {$wpdb->posts} WHERE ID = %d",
		$post_id
	)
);
echo $post->post_title;

// Як масив
$post = $wpdb->get_row(
	$wpdb->prepare(
		"SELECT * FROM {$wpdb->posts} WHERE ID = %d",
		$post_id
	),
	ARRAY_A
);
echo $post['post_title'];

// Як indexed array
$post = $wpdb->get_row(
	$wpdb->prepare(
		"SELECT * FROM {$wpdb->posts} WHERE ID = %d",
		$post_id
	),
	ARRAY_N
);
echo $post[0]; // post_title
```

### Метод get_results() - Багато рядків

```php
// Як об'єкти (за замовчуванням)
$posts = $wpdb->get_results(
	$wpdb->prepare(
		"SELECT * FROM {$wpdb->posts} WHERE post_author = %d LIMIT %d",
		$author_id,
		10
	)
);
foreach ($posts as $post) {
	echo $post->post_title;
}

// Як масиви
$posts = $wpdb->get_results(
	$wpdb->prepare(
		"SELECT * FROM {$wpdb->posts} WHERE post_author = %d",
		$author_id
	),
	ARRAY_A
);
foreach ($posts as $post) {
	echo $post['post_title'];
}
```

### Метод get_col() - Один стовпець

```php
// Отримати масив ID
$post_ids = $wpdb->get_col(
	$wpdb->prepare(
		"SELECT ID FROM {$wpdb->posts} WHERE post_type = %s",
		'post'
	)
);
print_r($post_ids); // [1, 2, 3, ...]
```

---

## ✏️ Insert, Update, Delete

### INSERT - Вставити

```php
// Простий INSERT
$result = $wpdb->insert(
	$wpdb->prefix . 'custom_table',
	[
		'user_id' => 5,
		'name' => 'John Doe',
		'email' => 'john@example.com',
		'created_at' => current_time('mysql'),
	],
	['%d', '%s', '%s', '%s'] // Формат для кожного значення
);

if ($result) {
	$inserted_id = $wpdb->insert_id;
	echo "Вставлено ID: " . $inserted_id;
} else {
	error_log('Insert failed: ' . $wpdb->last_error);
}
```

### UPDATE - Оновити

```php
$wpdb->update(
	$wpdb->prefix . 'custom_table',
	[
		'name' => 'Jane Doe',
		'updated_at' => current_time('mysql'),
	],
	['id' => 5],
	['%s', '%s'], // Формат для значень
	['%d'] // Формат для WHERE
);

echo "Рядків оновлено: " . $wpdb->rows_affected;
```

### DELETE - Видалити

```php
$wpdb->delete(
	$wpdb->prefix . 'custom_table',
	['id' => 5],
	['%d'] // Формат для WHERE
);

echo "Рядків видалено: " . $wpdb->rows_affected;
```

### REPLACE - Insert or Update

```php
// Якщо PRIMARY KEY існує - UPDATE, інакше INSERT
$wpdb->replace(
	$wpdb->prefix . 'custom_table',
	[
		'id' => 5,
		'name' => 'Updated Name',
	],
	['%d', '%s']
);
```

---

## 📦 Користувацькі таблиці

### Створення таблиці

```php
register_activation_hook(__FILE__, 'my_prefix_create_table');

function my_prefix_create_table()
{
	global $wpdb;

	$table_name = $wpdb->prefix . 'user_data';
	$charset_collate = $wpdb->get_charset_collate();

	$sql = "CREATE TABLE $table_name (
        id bigint(20) unsigned NOT NULL AUTO_INCREMENT,
        user_id bigint(20) unsigned NOT NULL,
        name varchar(255) NOT NULL,
        email varchar(100) NOT NULL,
        status varchar(20) NOT NULL DEFAULT 'active',
        created_at datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
        updated_at datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
        PRIMARY KEY (id),
        UNIQUE KEY email (email),
        KEY user_id (user_id),
        KEY status (status),
        FULLTEXT KEY name (name)
    ) $charset_collate;";

	require_once ABSPATH . 'wp-admin/includes/upgrade.php';
	dbDelta($sql);

	add_option('my_prefix_db_version', '1.0');
}
```

### dbDelta() Вимоги

- ✅ Кожне поле на своєму рядку
- ✅ Два пробіли перед PRIMARY KEY
- ✅ KEY замість INDEX
- ✅ Без апострофів навколо назв полів
- ✅ Повинна бути PRIMARY KEY
- ✅ NOT NULL для всіх полів

### Оновлення таблиці

```php
function my_prefix_update_db()
{
	$current_version = get_option('my_prefix_db_version', '1.0');

	if (version_compare($current_version, '1.1', '<')) {
		global $wpdb;
		$table_name = $wpdb->prefix . 'user_data';

		// Додати нове поле
		$wpdb->query(
			"ALTER TABLE $table_name ADD COLUMN phone varchar(20) DEFAULT NULL"
		);

		// Змінити тип поля
		$wpdb->query(
			"ALTER TABLE $table_name MODIFY COLUMN name varchar(500) NOT NULL"
		);

		// Додати індекс
		$wpdb->query(
			"ALTER TABLE $table_name ADD INDEX phone_index (phone)"
		);

		update_option('my_prefix_db_version', '1.1');
	}
}
add_action('plugins_loaded', 'my_prefix_update_db');
```

---

## 🔍 Складні запити

### JOIN запити

```php
$results = $wpdb->get_results(
	$wpdb->prepare(
		"SELECT p.ID, p.post_title, pm.meta_value
         FROM {$wpdb->posts} p
         INNER JOIN {$wpdb->postmeta} pm ON p.ID = pm.post_id
         WHERE p.post_type = %s AND pm.meta_key = %s
         ORDER BY p.post_date DESC
         LIMIT %d",
		'post',
		'_featured_image',
		10
	)
);
```

### GROUP BY запити

```php
// Підрахувати кількість постів по авторам
$results = $wpdb->get_results(
	"SELECT post_author, COUNT(*) as post_count
     FROM {$wpdb->posts}
     WHERE post_status = 'publish'
     GROUP BY post_author
     ORDER BY post_count DESC"
);

foreach ($results as $row) {
	echo "Author {$row->post_author}: {$row->post_count} posts\n";
}
```

### UNION запити

```php
$results = $wpdb->get_results(
	$wpdb->prepare(
		"SELECT ID, post_title, 'post' as type FROM {$wpdb->posts}
         WHERE post_type = %s AND post_status = %s
         UNION
         SELECT ID, comment_content, 'comment' as type FROM {$wpdb->comments}
         WHERE comment_approved = %d
         ORDER BY ID DESC
         LIMIT %d",
		'post',
		'publish',
		1,
		20
	)
);
```

---

## 💾 Транзакції

```php
global $wpdb;

$wpdb->query('START TRANSACTION');

try {
	// Операція 1
	$wpdb->insert(
		$wpdb->prefix . 'table1',
		['data' => 'value'],
		['%s']
	);

	// Операція 2
	$wpdb->update(
		$wpdb->prefix . 'table2',
		['count' => $new_count],
		['id' => 1],
		['%d'],
		['%d']
	);

	// Перевірити помилки
	if ($wpdb->last_error) {
		throw new Exception($wpdb->last_error);
	}

	// Все добре - COMMIT
	$wpdb->query('COMMIT');
	echo "Успішно!";
} catch (Exception $e) {
	$wpdb->query('ROLLBACK');
	error_log('Transaction failed: ' . $e->getMessage());
	wp_die('Помилка під час обробки');
}
```

---

## 🐛 Обробка помилок

```php
// Отримати останню помилку
if ($wpdb->last_error) {
	error_log('DB Error: ' . $wpdb->last_error);
	echo esc_html($wpdb->last_error);
}

// Останній запит (для налагодження)
error_log('Last query: ' . $wpdb->last_query);

// Кількість рядків, що були змінені
echo $wpdb->rows_affected; // -1, 0, 1, 2, ...

// Подавити помилки
$wpdb->suppress_errors();
// ... операції...
$wpdb->suppress_errors(false); // Ввімкнути назад

// Перевірити результат INSERT
if (false === $wpdb->last_result) {
	error_log('Insert failed: ' . $wpdb->last_error);
}
```

---

## ⚡ Оптимізація запитів

### Вибирайте лише потрібні стовпці

```php
// ❌ ПОВІЛЬНО - Всі стовпці
$posts = $wpdb->get_results(
	"SELECT * FROM {$wpdb->posts} WHERE post_type = 'post'"
);

// ✅ ШВИДКО - Лише потрібні
$posts = $wpdb->get_results(
	"SELECT ID, post_title, post_date FROM {$wpdb->posts} WHERE post_type = 'post'"
);
```

### Використовуйте LIMIT

```php
// Завжди обмежуйте результати
$posts = $wpdb->get_results(
	$wpdb->prepare(
		"SELECT ID, post_title FROM {$wpdb->posts}
         WHERE post_status = %s
         LIMIT %d",
		'publish',
		50 // Максимум 50 рядків
	)
);
```

### Кешування результатів

```php
$cache_key = 'my_posts_' . md5(serialize($query_args));

// Спробувати отримати з кеша
$posts = wp_cache_get($cache_key, 'my_group');

if (false === $posts) {
	// Якщо немає - запит
	$posts = $wpdb->get_results(
		$wpdb->prepare(
			"SELECT * FROM {$wpdb->posts} WHERE post_type = %s LIMIT %d",
			'post',
			20
		)
	);

	// Зберегти в кеш на 1 годину
	wp_cache_set($cache_key, $posts, 'my_group', HOUR_IN_SECONDS);
}

echo count($posts);
```

### Індекси

```php
// Видимо для WHERE, JOIN, ORDER BY
ALTER TABLE wp_custom_table ADD INDEX idx_user_id (user_id);
ALTER TABLE wp_custom_table ADD INDEX idx_status_date (status, created_at);

// UNIQUE індекс
ALTER TABLE wp_custom_table ADD UNIQUE INDEX idx_email (email);

// FULLTEXT для пошуку
ALTER TABLE wp_custom_table ADD FULLTEXT INDEX ft_name (name);
```

---

## 📊 Статистика

| Метрика | Значення |
|---------|----------|
| **Таблиці WordPress** | 11 основних |
| **Плейсхолдери** | 4 типи (%d, %f, %s, %i) |
| **Get методи** | 4 (var, row, results, col) |
| **CRUD операції** | Insert, Update, Delete, Replace |
| **Query методи** | 6+ різних типів |

---

**Версія:** 1.0 WordPress Database  
**Дата:** 11 січня 2026  
**Статус:** ✅ 100% готово
