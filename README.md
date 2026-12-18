# SneakMax — интернет-магазин кроссовок / Online shoe store / 运动鞋网店
> 🔗 **Демо-версия / Demo-version / 演示版: **

https://sneaker-store-wrxb.onrender.com/

**SneakMax** — это полноценный веб-проект, разработанный в рамках командной работы в школе Бюро20. Сайт представляет собой интернет-магазин с каталогом кроссовок, фильтрацией, интерактивным квизом для подбора обуви, формами обратной связи и загрузкой данных из Excel. / **SneakMax** - This is a full‑fledged web project developed as part of teamwork at the Bureau20 school. The website is an online store with a sneaker catalog, filtering, an interactive quiz for shoe selection, feedback forms, and data loading from Excel. / **SneakMax** - 这是一个完整的网络项目，是在Bureau20学校团队合作中开发的。 该网站是一个网上商店，拥有运动鞋目录、筛选功能、用于挑选鞋子的互动测验、反馈表单以及从Excel导入数据的功能。
## Установка и запуск / Installation and launch / 安装与启动
Для запуска проекта нужна версия Python 3.11.9 или новее. / To run the project, you need Python version 3.11.9 or later. / 运行该项目需要 Python 3.11.9 或更高版本。

Распакуйте архив с кодом в папку. Далее запустите командную строку и введите эту команду: / Unzip the archive with the code into a folder. Then launch the command line and enter this command: / 将代码压缩包解压到文件夹中。 然后打开命令提示符并输入以下命令：
```
pip install -r requirements.txt 
```

Её нужно выполнить в директории с файлами проекта. / It needs to be executed in the directory containing the project files. / 需要在包含项目文件的目录中执行它。

Если python-dotenv не установился автоматически, добавьте вручную: / If python-dotenv is not installed automatically, add it manually: / 如果 python-dotenv 没有自动安装，请手动添加：

```
pip install python-dotenv 
```

Далее нужен файл .env(Создайте его в корневой папке проекта). Его содержимое должно быть таким: / Next, you need a .env file (Create it in the project’s root folder). Its contents should be as follows: / 接下来需要一个 .env 文件（在项目根目录下创建）。 其内容应如下：

```

API_KEY="Ваш ключ от Resend"
 
```

⚠️ Важно: Для Gmail необходимо создать пароль приложения в настройках аккаунта Google (раздел «Безопасность» → «Пароли приложений»). Обычный пароль от почты не подойдёт. / Important: For Gmail, you need to create an app password in your Google account settings (section “Security” → “App passwords”). A regular email password will not work. / 重要提示：对于Gmail，您需要在Google帐户设置中创建应用程序密码（"安全"→"应用程序密码"部分）。 普通的电子邮件密码不起作用.

Подготовьте Excel-файлы в корневой папке проекта: / Prepare the Excel files in the project root folder: / 请在项目根目录下准备好Excel文件：

 1. База Данных кроссовки.xlsx

 2. База Данных люди.xlsx

 3. База Данных инста.xlsx

Структура таблицы для кроссовок: / Table structure for sneakers: / 运动鞋的表格结构:

| Название | Стоимость | Путь до картинки |
|----------|------|-------------|
| Nike Air Max Muse SE| 27999 | ./static/images/Nike_Air_Max_Muse_SE.jpg|

Структура таблицы для команды: / Table structure for the team: / 团队表格结构：

| Имя | Должность | Путь до картинки |
|----------|------|-------------|
| Святослав Шумаев| Фронтенд-разработчик | ./static/images/team-1.jpg|

Структура таблицы для инсты: / Table structure for Instagram: / Insta表的结构:

| Путь до картинки |
|-------------|
|./static/images/team-1.jpg|

Изображения поместите в папку static/images/. / Place the images in the static/images/ folder. / 请将图片放入 static/images/ 文件夹中。

Дальше хостим сайт: / Next, we host the website: / 接下来我们托管网站：
```
python app.py
```

Все готово! Чтобы увидеть страницу нужно перейти по [этому](http://127.0.0.1:5000) адресу. / All set! To see the page, you need to go to [this](http://127.0.0.1:5000) address. / 一切就绪！ 要查看页面，请访问[这个](http://127.0.0.1:5000)地址。

## Технологии / Technologies / 技术

### Фронтенд / Frontend / 前端

HTML5, CSS3, JavaScript

Адаптивная верстка / Adaptive layout / 自适应布局 (Flexbox/Grid)

Аккордеон в FAQ, интерактивный квиз, динамическая фильтрация / Accordion in the FAQ, interactive quiz, dynamic filtering. / 手风琴在常见问题解答中，互动测验，动态筛选

### Бекенд / Backend / 后端

Python + Flask

Jinja2 — шаблонизация / templatization / 模板化

Pandas — обработка Excel-данных / Excel data processing / Excel数据处理

API Resend — отправка писем на почту / sending emails / 发送邮件到邮箱


## Скриншоты / Screenshots / 屏幕截图:

![Шапка + Секция Hero](./static/images/1.png)

![Каталог с фильтром](./static/images/2.png)

![Секция About](./static/images/3.png)

![Квиз 1](./static/images/4.png)

![Квиз 2](./static/images/7.png)

![Квиз 3](./static/images/8.png)

![Секция Team](./static/images/5.png)

![Секция FAQ + Секция Contacts + Секция Instagram + подвал сайта](./static/images/6.png)

## Обратная связь / Feedback / 反馈

Письма отправляются через API Resend. Данные из формы обратной связи приходят на почту, указанную в json. Шаблон письма формируется в коде в переменной email_content. / The emails are sent via the Resend API. The data from the feedback form is sent to the email address specified in the json. The email template is generated in the code in the email_content variable. / 邮件通过 Resend API 发送。 反馈表单中的数据会发送到 JSON 中指定的邮箱。 邮件模板在代码中的 email_content 变量中生成。

## Особенности реализации / Implementation features / 实现特点

Контент (картинки товаров, команды и Инстаграмма) загружается из Excel, что позволяет обновлять данные без правки кода. / The content (product images, teams, and Instagram) is loaded from Excel, which allows you to update the data without editing the code. / 内容（商品图片、团队和Instagram）从Excel导入，这样无需修改代码即可更新数据。

Квиз состоит из нескольких шагов, переключение реализовано на JavaScript. / The quiz consists of several steps, and the switching is implemented in JavaScript. / 测验由几个步骤组成，切换功能是用 JavaScript 实现的。

FAQ свёрнут в аккордеон для экономии места. / The FAQ is folded into an accordion to save space. / 常见问题解答已折叠成手风琴式结构以节省空间。

Все формы отправляют данные с перезагрузкой страницы. / All forms send data with a page reload. / 所有表单都会在刷新页面时发送数据。

## Команда проекта / Project team / 项目团队

Святослав Шумаев — фронтенд-разработчик (HTML, CSS, JS, верстка, интерактивность) / Svyatoslav Shumaev is a frontend developer (HTML, CSS, JS, layout, interactivity). / 斯维亚托斯拉夫·舒马耶夫——前端开发工程师（HTML、CSS、JS、网页排版、交互设计）

Алексей Магер — бекенд-разработчик / Alexey Mager is a backend developer. / 阿列克谢·马格尔——后端开发工程师 (Python, Flask, Pandas, API Resend)

## Куратор проекта / Project curator / 项目负责人

Александр Дунчик - куратор проекта / Alexander Dunchik is a project curator / 亚历山大·敦奇克——项目策展人

## Цель проекта / The goal of the project / 项目目标

Проект выполнен в учебных целях в рамках командного проекта в школе Бюро20. Основная задача — закрепить навыки работы с Flask, шаблонизаторами, базами данных (Excel), а также разработку полноценного фронтенд-бэкенд взаимодействия. / The project was completed for educational purposes as part of a team project at the Bureau20 school. The main objective is to consolidate skills in working with Flask, template engines, databases (Excel), as well as to develop a full‑fledged frontend–backend interaction. / 本项目是为教学目的而在Bureau20学校团队项目框架内完成的。 主要任务是巩固使用Flask、模板引擎、数据库（Excel）的技能，以及开发完整的前端与后端交互。

## Лицензия / License / 许可证

Проект создан в образовательных целях. Все права на бренды и изображения принадлежат их владельцам. / The project was created for educational purposes. All rights to the brands and images belong to their owners. / 本项目仅为教育目的而创建。 所有品牌和图像的权利归其所有者所有。
