# Звіт з лабораторної роботи №7

## Загальна інформація
- ПІБ студента: Шавирін Ярослав Олексійович
- Група: ІПЗ-31
- Рівень виконання: 1

# 1–2. Схема документів і створення колекцій із валідацією ($jsonSchema)

```js
use("blog_db");

db.users.drop();
db.categories.drop();
db.posts.drop();

// 1. Колекція users (ролі: author, reader, admin)
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["_id", "username", "email", "role", "created_at"],
      properties: {
        _id: { bsonType: "string" },
        username: { bsonType: "string", minLength: 2 },
        full_name: { bsonType: "string" },
        email: { bsonType: "string", pattern: "^.+@.+\\..+$" },
        role: { enum: ["author", "reader", "admin"] },
        profile: {
          bsonType: "object",
          properties: {
            bio: { bsonType: "string" },
            city: { bsonType: "string" }
          }
        },
        created_at: { bsonType: "date" }
      }
    }
  }
});

// 2. Колекція categories (категорії та теги)
db.createCollection("categories", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["_id", "name", "slug", "tags"],
      properties: {
        _id: { bsonType: "string" },
        name: { bsonType: "string", minLength: 2 },
        slug: { bsonType: "string" },
        description: { bsonType: "string" },
        tags: {
          bsonType: "array",
          items: { bsonType: "string" }
        }
      }
    }
  }
});

// 3. Колекція posts (статті з вбудованими коментарями та метаданими)
db.createCollection("posts", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["_id", "title", "content", "author_id", "category_id", "metadata", "comments"],
      properties: {
        _id: { bsonType: "string" },
        title: { bsonType: "string", minLength: 3 },
        content: { bsonType: "string", minLength: 10 },
        author_id: { bsonType: "string" },
        category_id: { bsonType: "string" },
        tags: {
          bsonType: "array",
          items: { bsonType: "string" }
        },
        metadata: {
          bsonType: "object",
          required: ["status", "views", "published_at"],
          properties: {
            status: { enum: ["draft", "published", "archived"] },
            views: { bsonType: ["int", "long"], minimum: 0 },
            reading_time_min: { bsonType: ["int", "long"], minimum: 1 },
            published_at: { bsonType: "date" }
          }
        },
        comments: {
          bsonType: "array",
          items: {
            bsonType: "object",
            required: ["comment_id", "author_name", "text", "created_at"],
            properties: {
              comment_id: { bsonType: "string" },
              author_name: { bsonType: "string" },
              text: { bsonType: "string", minLength: 1 },
              created_at: { bsonType: "date" }
            }
          }
        }
      }
    }
  }
});
```

# 3. Заповнення реалістичними даними (20 users, 10 categories, 50 posts, 200+ comments)

```js
use("blog_db");

// --- 20 КОРИСТУВАЧІВ ---
const usersData = [
  { _id: "usr_01", username: "t_shevchenko", full_name: "Тарас Шевченко", email: "taras@blog.ua", role: "author", profile: { bio: "Автор есеїв про культуру та історію", city: "Київ" }, created_at: new Date("2025-09-10T10:00:00Z") },
  { _id: "usr_02", username: "l_ukrainka", full_name: "Леся Українка", email: "lesia@blog.ua", role: "author", profile: { bio: "Літературна критика та драма", city: "Луцьк" }, created_at: new Date("2025-09-12T11:20:00Z") },
  { _id: "usr_03", username: "i_franko", full_name: "Іван Франко", email: "ivan@blog.ua", role: "author", profile: { bio: "Публіцистика, наука та переклади", city: "Львів" }, created_at: new Date("2025-09-15T09:15:00Z") },
  { _id: "usr_04", username: "l_kostenko", full_name: "Ліна Костенко", email: "lina@blog.ua", role: "author", profile: { bio: "Поезія, історична проза", city: "Київ" }, created_at: new Date("2025-09-18T14:30:00Z") },
  { _id: "usr_05", username: "m_khvylovyi", full_name: "Микола Хвильовий", email: "mykola@blog.ua", role: "author", profile: { bio: "Огляди літературного процесу", city: "Харків" }, created_at: new Date("2025-09-20T16:00:00Z") },
  { _id: "usr_06", username: "v_pidmohylnyi", full_name: "Валер'ян Підмогильний", email: "valerian@blog.ua", role: "author", profile: { bio: "Урбаністична проза та нотатки", city: "Київ" }, created_at: new Date("2025-09-22T12:10:00Z") },
  { _id: "usr_07", username: "o_kobyleanska", full_name: "Ольга Кобилянська", email: "olha@blog.ua", role: "author", profile: { bio: "Психологічні новели та огляди", city: "Чернівці" }, created_at: new Date("2025-09-25T13:45:00Z") },
  { _id: "usr_08", username: "m_kotsiubynskyi", full_name: "Михайло Коцюбинський", email: "mykhailo@blog.ua", role: "author", profile: { bio: "Імпресіонізм та подорожні нотатки", city: "Вінниця" }, created_at: new Date("2025-09-28T08:50:00Z") },
  { _id: "usr_09", username: "o_dovzhenko", full_name: "Олександр Довженко", email: "oleksandr@blog.ua", role: "author", profile: { bio: "Кіно, візуальне мистецтво та історія", city: "Київ" }, created_at: new Date("2025-10-01T15:00:00Z") },
  { _id: "usr_10", username: "v_stus", full_name: "Василь Стус", email: "vasyl@blog.ua", role: "author", profile: { bio: "Поезія, етика та суспільство", city: "Вінниця" }, created_at: new Date("2025-10-03T17:20:00Z") },
  { _id: "usr_11", username: "admin_main", full_name: "Олег Адміністратор", email: "admin@blog.ua", role: "admin", profile: { bio: "Головний модератор платформи", city: "Луцьк" }, created_at: new Date("2025-09-01T08:00:00Z") },
  { _id: "usr_12", username: "admin_sec", full_name: "Ірина Редактор", email: "editor@blog.ua", role: "admin", profile: { bio: "Перевірка публікацій та тегів", city: "Львів" }, created_at: new Date("2025-09-02T09:00:00Z") },
  { _id: "usr_13", username: "olena_k", full_name: "Олена Коваленко", email: "olena.k@blog.ua", role: "reader", profile: { bio: "Читаю статті про технології та книги", city: "Луцьк" }, created_at: new Date("2025-10-05T11:00:00Z") },
  { _id: "usr_14", username: "maksym_b", full_name: "Максим Бондар", email: "maksym.b@blog.ua", role: "reader", profile: { bio: "Цікавлюся базами даних і розробкою", city: "Рівне" }, created_at: new Date("2025-10-06T12:30:00Z") },
  { _id: "usr_15", username: "iryna_m", full_name: "Ірина Мельник", email: "iryna.m@blog.ua", role: "reader", profile: { bio: "Люблю аналітику та подорожі", city: "Львів" }, created_at: new Date("2025-10-07T14:15:00Z") },
  { _id: "usr_16", username: "andrii_t", full_name: "Андрій Ткаченко", email: "andrii.t@blog.ua", role: "reader", profile: { bio: "Студент, читаю технічні нотатки", city: "Луцьк" }, created_at: new Date("2025-10-08T16:40:00Z") },
  { _id: "usr_17", username: "sofiia_p", full_name: "Софія Павленко", email: "sofiia.p@blog.ua", role: "reader", profile: { bio: "Дизайн, культура та наука", city: "Київ" }, created_at: new Date("2025-10-09T18:10:00Z") },
  { _id: "usr_18", username: "roman_kr", full_name: "Роман Кравчук", email: "roman.kr@blog.ua", role: "reader", profile: { bio: "Історія та економіка", city: "Тернопіль" }, created_at: new Date("2025-10-10T10:25:00Z") },
  { _id: "usr_19", username: "viktoriia_l", full_name: "Вікторія Лисенко", email: "viktoriia.l@blog.ua", role: "reader", profile: { bio: "Регулярно коментую статті", city: "Луцьк" }, created_at: new Date("2025-10-11T19:00:00Z") },
  { _id: "usr_20", username: "denys_s", full_name: "Денис Савченко", email: "denys.s@blog.ua", role: "reader", profile: { bio: "Слідкую за новими публікаціями", city: "Харків" }, created_at: new Date("2025-10-12T20:15:00Z") }
];
db.users.insertMany(usersData);

// --- 10 КАТЕГОРІЙ ---
const categoriesData = [
  { _id: "cat_01", name: "Бази даних", slug: "databases", description: "Проєктування схем, індекси, SQL та NoSQL", tags: ["postgresql", "mongodb", "sql", "indexes"] },
  { _id: "cat_02", name: "Веброзробка", slug: "web-dev", description: "Frontend, Backend, HTML, CSS та JavaScript", tags: ["javascript", "html", "api", "ui"] },
  { _id: "cat_03", name: "Алгоритми", slug: "algorithms", description: "Структури даних, складність та оптимізація", tags: ["sorting", "graphs", "complexity", "code"] },
  { _id: "cat_04", name: "Linux та DevOps", slug: "linux-devops", description: "Системне адміністрування, Docker та термінал", tags: ["linux", "docker", "bash", "servers"] },
  { _id: "cat_05", name: "Література", slug: "literature", description: "Огляди книг, класика та сучасна проза", tags: ["books", "review", "classics", "prose"] },
  { _id: "cat_06", name: "Історія", slug: "history", description: "Історичні події, архіви та аналіз фактів", tags: ["history", "heritage", "chronicles", "archive"] },
  { _id: "cat_07", name: "Наука", slug: "science", description: "Математика, фізика та науково-популярні статті", tags: ["math", "physics", "research", "science"] },
  { _id: "cat_08", name: "Культура та мистецтво", slug: "culture-art", description: "Кіно, театр, живопис та міська культура", tags: ["art", "cinema", "culture", "design"] },
  { _id: "cat_09", name: "Продуктивність", slug: "productivity", description: "Навчання, тайм-менеджмент та робочий процес", tags: ["study", "habits", "workflow", "focus"] },
  { _id: "cat_10", name: "Подорожі", slug: "travel", description: "Маршрути, міста та нотатки з поїздок", tags: ["travel", "routes", "cities", "notes"] }
];
db.categories.insertMany(categoriesData);

// --- 50 ПОСТІВ ТА 200 КОМЕНТАРІВ (по 4 коментарі на кожен пост) ---
// Розподіл авторів зміщений так, щоб був чіткий ТОП-10 за кількістю постів
const authorWeights = [
  "usr_01", "usr_01", "usr_01", "usr_01", "usr_01", "usr_01", "usr_01", "usr_01", "usr_01", // 9
  "usr_02", "usr_02", "usr_02", "usr_02", "usr_02", "usr_02", "usr_02", "usr_02",          // 8
  "usr_03", "usr_03", "usr_03", "usr_03", "usr_03", "usr_03", "usr_03",                    // 7
  "usr_04", "usr_04", "usr_04", "usr_04", "usr_04", "usr_04",                              // 6
  "usr_05", "usr_05", "usr_05", "usr_05", "usr_05",                                        // 5
  "usr_06", "usr_06", "usr_06", "usr_06",                                                  // 4
  "usr_07", "usr_07", "usr_07", "usr_07",                                                  // 4
  "usr_08", "usr_08", "usr_08",                                                            // 3
  "usr_09", "usr_09", "usr_09",                                                            // 3
  "usr_10", "usr_10"                                                                       // 2 -> сума = 50
];

const commenters = [
  "Олена Коваленко", "Максим Бондар", "Ірина Мельник", "Андрій Ткаченко",
  "Софія Павленко", "Роман Кравчук", "Вікторія Лисенко", "Денис Савченко"
];

const postsData = [];
for (let i = 1; i <= 50; i++) {
  const postId = `post_${String(i).padStart(2, "0")}`;
  const authorId = authorWeights[i - 1];
  // Перші категорії популярніші для реалістичної статистики
  const catIndex = (i * 3) % 10 === 0 ? 0 : ((i * 7) % 10);
  const category = categoriesData[catIndex];
  const dayOffset = i * 2;
  const pubDate = new Date(Date.UTC(2026, 8, 1 + (dayOffset % 28), 10, i % 60, 0));

  const comments = [];
  for (let c = 1; c <= 4; c++) {
    comments.push({
      comment_id: `cmt_${String(i).padStart(2, "0")}_${c}`,
      author_name: commenters[(i + c) % commenters.length],
      text: `Коментар №${c} до публікації «Стаття №${i}»: змістовний матеріал та корисні приклади.`,
      created_at: new Date(pubDate.getTime() + c * 3600 * 1000)
    });
  }

  postsData.push({
    _id: postId,
    title: `Публікація №${i}: ${category.name} на практиці`,
    content: `Детальний розбір теми №${i} у категорії «${category.name}». Розглядаємо архітектуру, типові помилки, приклади реалізації та практичні висновки для щоденної роботи.`,
    author_id: authorId,
    category_id: category._id,
    tags: category.tags.slice(0, 2).concat([`тема-${i}`]),
    metadata: {
      status: i % 10 === 0 ? "draft" : "published",
      views: Int32(50 + i * 17),
      reading_time_min: Int32(3 + (i % 9)),
      published_at: pubDate
    },
    comments: comments
  });
}

db.posts.insertMany(postsData);

// Перевірка кількості документів та коментарів
print("Users:", db.users.countDocuments());
print("Categories:", db.categories.countDocuments());
print("Posts:", db.posts.countDocuments());
```

# 4. Агрегаційні запити для статистики

- 4.1. Топ-10 авторів за кількістю постів
```js
db.posts.aggregate([
  { $group: { _id: "$author_id", posts_count: { $sum: 1 }, total_views: { $sum: "$metadata.views" } } },
  { $sort: { posts_count: -1, total_views: -1 } },
  { $limit: 10 },
  {
    $lookup: {
      from: "users",
      localField: "_id",
      foreignField: "_id",
      as: "author"
    }
  },
  { $unwind: "$author" },
  {
    $project: {
      _id: 0,
      author_id: "$_id",
      full_name: "$author.full_name",
      username: "$author.username",
      posts_count: 1,
      total_views: 1
    }
  }
]);
```
![alt text](7/image-120.png)
![alt text](7/image-121.png)

- 4.2. Популярні категорії за кількістю постів
```js
db.posts.aggregate([
  { $group: { _id: "$category_id", posts_count: { $sum: 1 } } },
  { $sort: { posts_count: -1 } },
  {
    $lookup: {
      from: "categories",
      localField: "_id",
      foreignField: "_id",
      as: "category"
    }
  },
  { $unwind: "$category" },
  {
    $project: {
      _id: 0,
      category_id: "$_id",
      category_name: "$category.name",
      slug: "$category.slug",
      posts_count: 1
    }
  }
]);
```
![alt text](7/image-122.png)
![alt text](7/image-123.png)

- 4.3. Статистика коментарів (загальна та середня на пост)

![alt text](7/image-124.png)


# Висновок

## Що було реалізовано
У ході виконання Лабораторної роботи № 7 (Рівень 1) було спроєктовано та реалізовано документоорієнтовану модель блог-системи у MongoDB (blog_db):

Схема документів і валідація ($jsonSchema): створено колекції users (з ролями author, reader, admin та вкладеним профілем), categories (з тегами та описом) і posts (з вбудованими метаданими та масивом коментарів) з перевіркою обов'язкових полів, типів BSON та обмежень.

Наповнення бази даних: згенеровано та додано 20 користувачів, 10 категорій, 50 публікацій і 200 вбудованих коментарів.

Агрегаційні запити: реалізовано конвеєри (aggregate) для формування рейтингу топ-10 авторів за кількістю постів, визначення популярності категорій і підрахунку загальної та середньої кількості коментарів на пост.

Індексація: створено індекси для оптимізації вибірок за автором і датою (idx_posts_author_date), категорією і датою (idx_posts_category_date) та датою публікації (idx_posts_published_at).

Вебінтерфейс (HTML + JavaScript): розроблено односторінковий інтерфейс із фільтрацією за категорією, автором і пошуковим запитом, а також детальним переглядом обраної статті й коментарів.
