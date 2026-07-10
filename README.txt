PÃO DA VOVÓ — статическая сборка (launch-ready)
================================================

СТРУКТУРА (чистые URL):
  /                              index.html
  /recepty/                      каталог рецептов
  /recepty/pao-de-queijo/        статья (RU)
  /recepty/pao-caseiro/          статья (RU)
  /pt/receitas/pao-de-queijo/    статья (PT-BR)
  /pt/receitas/pao-caseiro/      статья (PT-BR)
  /shkola-pekarya/               Школа пекаря
  /obo-mne/                      Обо мне
  robots.txt, sitemap.xml, .htaccess, 404.html

ЗАПУСК СЕГОДНЯ:
  1. Загрузите всё содержимое папки в корень сайта (public_html / www).
     ВАЖНО: перед заливкой замените домен paodavovo.example на ваш реальный
     во всех файлах (canonical, hreflang, og:url, sitemap.xml, robots.txt).
  2. Убедитесь, что сервер — Apache и .htaccess включён (AllowOverride All).
     Для Nginx перенесите правила из .htaccess в конфиг (HTTPS-редирект,
     gzip, Cache-Control, error_page 404).
  3. Повесьте SSL-сертификат (Let's Encrypt) — HTTPS обязателен.
  4. В Google Search Console: добавьте сайт -> Sitemaps -> отправьте
     https://ВАШ-ДОМЕН/sitemap.xml
  5. Проверьте: Rich Results Test (Schema), PageSpeed Insights (мобайл),
     hreflang.org (мультиязычность).


  --- PT-BR ВЕТКА (гео Бразилия) ---
  /pt/                           главная (PT)
  /pt/receitas/                  каталог (PT)
  /pt/receitas/pao-de-queijo/    рецепт (PT)
  /pt/receitas/pao-caseiro/      рецепт (PT)
  /pt/escola-do-padeiro/         Escola do padeiro
  /pt/sobre-mim/                 Sobre mim

  Все RU- и PT-страницы связаны двунаправленным hreflang (ru / pt-BR / x-default).
  В шапке каждой страницы есть переключатель языка (RU <-> PT).

ФОТО:
  На главной и в статьях бабушка/блюда — SVG-заглушки. В коде помечены
  комментарии, куда вставить реальные фото (формат WebP, с width/height).
