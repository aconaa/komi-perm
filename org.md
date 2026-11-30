<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Коми-пермяки: народ, который возвращает себе голос</title>
  <meta name="description" content="Информационный сайт о культуре, истории, мифологии, природе, языке и кухне коми-пермяков — коренного народа Пермского края." />
  <style>
    :root {
      --bg: #f7f3ec;
      --bg-alt: #efe6d8;
      --text: #2b2620;
      --muted: #6b6156;
      --accent: #8a3b2e;
      --accent-2: #2f5d50;
      --card: #ffffff;
      --radius: 16px;
      --shadow: 0 8px 24px rgba(43, 38, 32, 0.08);
      --max: 1080px;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      font-family: "Segoe UI", "Helvetica Neue", Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    h1, h2, h3 {
      font-family: Georgia, "Times New Roman", serif;
      line-height: 1.2;
      margin: 0 0 0.5em;
    }

    a { color: var(--accent); }
    img { max-width: 100%; display: block; }

    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(247, 243, 236, 0.92);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid rgba(43, 38, 32, 0.08);
    }

    .nav {
      max-width: var(--max);
      margin: 0 auto;
      padding: 12px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .logo {
      font-family: Georgia, serif;
      font-weight: bold;
      font-size: 1.1rem;
      color: var(--text);
      text-decoration: none;
      white-space: nowrap;
    }

    .logo span { color: var(--accent); }

    .nav-links {
      display: flex;
      gap: 16px;
      list-style: none;
      margin: 0;
      padding: 0;
      flex-wrap: wrap;
      justify-content: flex-end;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--muted);
      font-size: 0.93rem;
      padding: 4px 0;
      border-bottom: 2px solid transparent;
      transition: color 0.2s, border-color 0.2s;
    }

    .nav-links a:hover {
      color: var(--accent);
      border-bottom-color: var(--accent);
    }

    .hero {
      max-width: var(--max);
      margin: 0 auto;
      padding: 72px 20px 56px;
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 40px;
      align-items: center;
    }

    .hero h1 {
      font-size: clamp(2rem, 5vw, 3.2rem);
      color: var(--text);
    }

    .hero h1 em {
      font-style: normal;
      color: var(--accent);
    }

    .hero p {
      font-size: 1.15rem;
      color: var(--muted);
      max-width: 46ch;
    }

    .hero-badge {
      display: inline-block;
      background: var(--accent-2);
      color: #fff;
      font-size: 0.8rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 18px;
    }

    /* ---------- Полупрозрачная картинка леса ---------- */
    .hero-visual {
      min-height: 320px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }

    .hero-image {
      width: 100%;
      height: 100%;
      min-height: 320px;
      object-fit: cover;
      opacity: 1.00;
      border-radius: var(--radius);
    }

    section { padding: 56px 20px; }
    section:nth-of-type(even) { background: var(--bg-alt); }

    .container {
      max-width: var(--max);
      margin: 0 auto;
    }

    .section-title {
      font-size: clamp(1.6rem, 3.5vw, 2.2rem);
      margin-bottom: 8px;
    }

    .section-sub {
      color: var(--muted);
      max-width: 65ch;
      margin-bottom: 32px;
    }

    /* ---------- О народе: текст без карточек ---------- */
    .history-text {
      max-width: 75ch;
    }

    .history-text h3 {
      font-size: 1.3rem;
      margin-top: 28px;
      margin-bottom: 6px;
      color: var(--accent);
    }

    .history-text h3:first-child { margin-top: 0; }

    .history-text p {
      margin: 0 0 12px;
      color: var(--muted);
      font-size: 1rem;
    }

    .history-text strong {
      color: var(--text);
      font-weight: 600;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 22px;
    }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: var(--shadow);
      border-top: 4px solid var(--accent);
    }

    .card h3 { font-size: 1.25rem; margin-bottom: 8px; }
    .card p { margin: 0; color: var(--muted); font-size: 0.97rem; }

    .card .tag {
      display: inline-block;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--accent-2);
      font-weight: 600;
      margin-bottom: 10px;
    }

    /* ---------- Территория и природа с картинками ---------- */
    .nature-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 22px;
    }

    .nature-item {
      background: var(--card);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      border-top: 4px solid var(--accent-2);
    }

    .nature-item img {
      width: 100%;
      height: 190px;
      object-fit: cover;
      background: #ddd;
    }

    .nature-item .nature-content { padding: 22px 24px 26px; }

    .nature-item h3 {
      font-size: 1.15rem;
      margin-bottom: 8px;
      color: var(--accent-2);
    }

    .nature-item p {
      margin: 0 0 10px;
      font-size: 0.94rem;
      color: var(--muted);
    }

    .nature-item ul {
      margin: 0;
      padding-left: 18px;
      font-size: 0.93rem;
      color: var(--muted);
    }

    .nature-item li { margin-bottom: 4px; }

    .nature-item li strong {
      color: var(--text);
      font-weight: 600;
    }

    .nature-item .stat {
      display: inline-block;
      background: var(--bg-alt);
      color: var(--accent);
      font-weight: 700;
      font-size: 0.85rem;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .food-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 22px;
    }

    .food-item {
      background: var(--card);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
    }

    .food-item img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      background: #ddd;
    }

    .food-item .food-content { padding: 18px 20px 22px; }

    .food-item h3 {
      font-size: 1.15rem;
      margin-bottom: 6px;
      color: var(--accent);
    }

    .food-item p {
      margin: 0;
      font-size: 0.93rem;
      color: var(--muted);
    }

    .lang-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 16px;
      margin-top: 24px;
    }

    .lang-card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      border-left: 4px solid var(--accent-2);
      text-align: center;
    }

    .lang-card .word {
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--accent-2);
      display: block;
      margin-bottom: 4px;
    }

    .lang-card .meaning {
      font-size: 1rem;
      color: var(--text);
      font-weight: 600;
      margin-bottom: 2px;
    }

    .lang-card .note {
      font-size: 0.85rem;
      color: var(--muted);
    }

    /* ---------- Куда пойти: без иконок ---------- */
    .place-list {
      list-style: none;
      padding: 0;
      margin: 0;
      display: grid;
      gap: 16px;
    }

    .place-list li {
      background: var(--card);
      border-radius: var(--radius);
      padding: 20px 24px;
      box-shadow: var(--shadow);
    }

    .place-list p { margin: 0; color: var(--muted); font-size: 0.95rem; }

    .place-list h3 {
      font-size: 1.1rem;
      margin-bottom: 4px;
    }

    .place-list h3 a {
      color: var(--accent-2);
      text-decoration: underline;
      text-decoration-thickness: 1px;
      text-underline-offset: 3px;
      transition: color 0.2s;
    }

    .place-list h3 a:hover { color: var(--accent); }

    .quiz {
      background: var(--card);
      border-radius: var(--radius);
      padding: 28px;
      box-shadow: var(--shadow);
      max-width: 720px;
    }

    .quiz-progress {
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 10px;
      text-transform: uppercase;
      letter-spacing: 0.06em;
    }

    .quiz-question {
      font-size: 1.15rem;
      font-weight: 600;
      margin-bottom: 16px;
    }

    .quiz-options {
      display: grid;
      gap: 10px;
      margin-bottom: 18px;
    }

    .quiz-options button {
      text-align: left;
      padding: 12px 16px;
      border-radius: 10px;
      border: 1.5px solid rgba(43, 38, 32, 0.15);
      background: var(--bg);
      font-size: 0.98rem;
      cursor: pointer;
      transition: border-color 0.2s, background 0.2s, transform 0.1s;
      font-family: inherit;
      color: var(--text);
    }

    .quiz-options button:hover:not(:disabled) {
      border-color: var(--accent);
      background: #fff;
    }

    .quiz-options button:active:not(:disabled) { transform: scale(0.99); }

    .quiz-options button.correct {
      background: #e3f2e9;
      border-color: var(--accent-2);
      color: #1f4438;
      font-weight: 600;
    }

    .quiz-options button.wrong {
      background: #fbe9e7;
      border-color: var(--accent);
      color: #7a2e22;
    }

    .quiz-options button:disabled { cursor: default; }

    .quiz-feedback {
      min-height: 1.4em;
      font-size: 0.95rem;
      color: var(--muted);
      margin-bottom: 14px;
    }

    .quiz-next {
      background: var(--accent);
      color: #fff;
      border: none;
      padding: 11px 22px;
      border-radius: 999px;
      font-size: 0.95rem;
      cursor: pointer;
      font-family: inherit;
      transition: background 0.2s;
    }

    .quiz-next:hover { background: #6f2d22; }
    .quiz-next:disabled { opacity: 0.5; cursor: default; }

    footer {
      background: var(--text);
      color: #d9d2c7;
      padding: 36px 20px;
      text-align: center;
      font-size: 0.9rem;
    }

    footer a { color: #f0c9a8; }

    @media (max-width: 820px) {
      .hero { grid-template-columns: 1fr; padding-top: 48px; }
      .hero-visual { min-height: 200px; }
      .hero-image { min-height: 200px; }
      .nav { flex-direction: column; align-items: flex-start; }
      .nav-links { justify-content: flex-start; gap: 12px; }
      .nature-item img { height: 170px; }
    }

    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      * { transition: none !important; }
    }
  </style>
</head>
<body>

  <header>
    <nav class="nav">
      <a class="logo" href="#top">Коми-<span>пермяки</span></a>
      <ul class="nav-links">
        <li><a href="#about">О народе</a></li>
        <li><a href="#mythology">Мифология</a></li>
        <li><a href="#nature">Территория и природа</a></li>
        <li><a href="#food">Кухня</a></li>
        <li><a href="#language">Язык</a></li>
        <li><a href="#places">Куда пойти</a></li>
        <li><a href="#quiz">Викторина</a></li>
      </ul>
    </nav>
  </header>

  <main id="top">

    <section class="hero" aria-labelledby="hero-title">
      <div>
        <span class="hero-badge">Коренной народ Прикамья</span>
        <h1 id="hero-title">Народ, который <em>возвращает себе голос</em></h1>
        <p>
          Коми-пермяки живут на северо-западе Пермского края веками. Их язык
          относят к исчезающим, но сегодня молодые люди снова говорят на нём,
          открывают пространства, снимают видео и пекут шаньги. Этот сайт —
          точка входа в живую культуру, а не в музейный экспонат.
        </p>
      </div>
      <div class="hero-visual">
        <img
          class="hero-image"
          src="https://avatars.mds.yandex.net/i?id=d6b053b35d55e9f24651f27a88a9f54e_l-5875933-images-thumbs&n=13"
          alt="Изображение леса"
          loading="lazy"
        />
      </div>
    </section>

    <!-- ================= О НАРОДЕ ================= -->
    <section id="about" aria-labelledby="about-title">
      <div class="container">
        <h2 class="section-title" id="about-title">О народе: история округа и народа</h2>
        <p class="section-sub">
          Коми-пермяки — финно-угорский народ, коренное население Пермского
          края. Их история — это путь от древних племён Прикамья до
          современного Коми-Пермяцкого округа, который сегодня является
          частью Пермского края, но сохраняет свой язык, культуру и
          административную идентичность.
        </p>
        <div class="history-text">
          <h3>Древность: племена Прикамья</h3>
          <p>Предки коми-пермяков формировались на территории Верхнего и Среднего Прикамья. Археологические культуры железного века и средневековья связывают с финно-угорским населением, которое занималось охотой, рыболовством, земледелием и металлургией. Именно к этому периоду относится знаменитый <strong>пермский звериный стиль</strong> — бронзовые и медные фигурки с образами лосей, медведей и птиц.</p>

          <h3>Средневековье: Пермь Великая</h3>
          <p>В письменных источниках земли Прикамья известны как <strong>«Пермь Великая»</strong>. В XIV–XV веках здесь начинается христианизация, связанная с деятельностью епископа <strong>Стефана Пермского</strong>. Постепенно формируется этнос, который в источниках называется «пермяки» — предки современных коми-пермяков.</p>

          <h3>XVIII–XIX века: в составе Российской империи</h3>
          <p>Земли коми-пермяков входили в состав <strong>Пермской губернии</strong>. Развивались солеварение, горнозаводская промышленность и торговля. При этом сельские районы сохраняли традиционный уклад: охоту, рыболовство, земледелие и промыслы. Язык и обычаи передавались из поколения в поколение.</p>

          <h3>1925 год: образование округа</h3>
          <p>В 1925 году был образован <strong>Коми-Пермяцкий национальный округ</strong> с центром в Кудымкаре. Это стало важным шагом для сохранения языка и культуры: появились школы на коми-пермяцком языке, книги, газеты и учреждения культуры.</p>

          <h3>2005 год: в составе Пермского края</h3>
          <p>В 2005 году Коми-Пермяцкий автономный округ вошёл в состав нового субъекта — <strong>Пермского края</strong> — как административно-территориальная единица с особым статусом. Округ сохранил своё название, центр в Кудымкаре и культурную автономию.</p>
        </div>
      </div>
    </section>

    <!-- ================= МИФОЛОГИЯ ================= -->
    <section id="mythology" aria-labelledby="mythology-title">
      <div class="container">
        <h2 class="section-title" id="mythology-title">Мифология: мир, в котором всё живое</h2>
        <p class="section-sub">
          Традиционные верования коми-пермяков не были «религией» в привычном
          смысле: это была система объяснений, как устроен лес, дом, река и
          человек. Мир делился на несколько слоёв, а у каждого места был свой
          хозяин — и у каждого хозяина было имя.
        </p>
        <div class="grid">
          <article class="card">
            <span class="tag">Устройство мира</span>
            <h3>Ен и Куль</h3>
            <p>Мир создан двумя началами-демиургами: <strong>Ен</strong> — добрый дух верхнего мира, создатель солнца, звёзд и людей; <strong>Куль</strong> — хозяин нижнего мира и злых духов. В поздних мифах Куль стал антиподом Ена, а с принятием христианства — дьяволом.</p>
          </article>
          <article class="card">
            <span class="tag">Духи природы</span>
            <h3>Вӧрись и Ваись</h3>
            <p>Лешего называли <strong>Вӧрись</strong> (или Татидмыс — эвфемизм, «такой-то»), водяного — <strong>Ваись</strong> (или Ва бес). Охотник шёл в лес «в гости» и соблюдал правила: не шуметь, не брать лишнего, благодарить за добычу.</p>
          </article>
          <article class="card">
            <span class="tag">Дом</span>
            <h3>Баняаёаээ и ичепики</h3>
            <p>У каждого дома и бани были свои духи-покровители. <strong>Баняаёаээ</strong> — банные духи, <strong>ичепики</strong> — водяные духи умерших младенцев. От них зависело благополучие семьи, поэтому при переезде и строительстве совершали особые обряды.</p>
          </article>
          <article class="card">
            <span class="tag">Вода</span>
            <h3>Духи рек и озёр</h3>
            <p>Вода в мифологии — граница между мирами. Реки и озёра населяли духи во главе с <strong>Ваись</strong>. Рыбаки просили у них удачи и не нарушали запретов, а водяного иногда называли «Куйим чуня тётка» — «тётка с тремя носами» (табуистическое имя).</p>
          </article>
          <article class="card">
            <span class="tag">Сказания</span>
            <h3>Ойпель и Сюра-пеля</h3>
            <p><strong>Ойпель</strong> — могущественная сила, способная уберечь людей от болезней и отводить вражескую напасть. <strong>Сюра-пеля</strong> — фантастический лесной дух, рогатый и ушастый. <strong>Луншерика</strong> (Луншерка) — женское божество, гулявшее по ржаному полю и ускоряющее плодоносящие силы.</p>
          </article>
          <article class="card">
            <span class="tag">Обряды</span>
            <h3>Праздники и запреты</h3>
            <p>Мифология жила в обрядах: календарные праздники, запреты на определенные дни, правила поведения в лесу и у воды. Северное сияние считалось моментом, когда открываются двери небесного жилища Ена — и можно обратиться к нему с просьбой.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- ================= ТЕРРИТОРИЯ И ПРИРОДА (С КАРТИНКАМИ) ================= -->
    <section id="nature" aria-labelledby="nature-title">
      <div class="container">
        <h2 class="section-title" id="nature-title">Территория и природа</h2>
        <p class="section-sub">
          Главная река Коми-Пермяцкого округа — Иньва. На ней стоит Кудымкар,
          вдоль неё расположены старинные деревни, а её берега до сих пор
          кормят рыболовов и охотников.
        </p>
        <div class="nature-grid">

          <article class="nature-item">
            <img
              src="https://sun9-46.vkuserphoto.ru/s/v1/ig2/KnrRL1TeFBpzCpjVAaxaD5BUvBkX5cyOOTLkOxzUzn0wy7SKqnfPg7DMEqscLfj-8iTCajbqTfBJGiP7Z1Aoibxs.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,807x605&from=bu&cs=640x0"
              alt="Река Иньва — правый приток Камы"
              loading="lazy"
            />
            <div class="nature-content">
              <span class="stat">Главная река</span>
              <h3>Иньва</h3>
              <p>Правый приток Камы, впадает в Камское водохранилище. Именно на Иньве, при впадении реки Кувы, стоит Кудымкар — административный центр округа.</p>
              <ul>
                <li><strong>Длина:</strong> 257 км</li>
                <li><strong>Площадь бассейна:</strong> 5 920 км²</li>
                <li><strong>Исток:</strong> Верхнекамская возвышенность</li>
                <li><strong>Крупный приток:</strong> Велва (левый)</li>
                <li><strong>Города на реке:</strong> Кудымкар</li>
                <li><strong>Режим:</strong> замерзает в начале ноября, вскрывается в конце апреля</li>
              </ul>
            </div>
          </article>

          <article class="nature-item">
            <img
              src="https://avatars.mds.yandex.net/i?id=0bb808f47c03a1fba7ecfb13233cf304cddefd43-4698038-images-thumbs&n=13"
              alt="Притоки Иньвы — Кува, Велва, Юсьва"
              loading="lazy"
            />
            <div class="nature-content">
              <span class="stat">Притоки</span>
              <h3>Кува, Велва, Юсьва</h3>
              <p>Иньва собирает воду с большой территории округа. Самые заметные притоки — Кува (на ней стоит Кудымкар), Велва и Юсьва.</p>
              <ul>
                <li><strong>Кува:</strong> левый приток, впадает в Иньву у Кудымкара</li>
                <li><strong>Велва:</strong> крупный левый приток</li>
                <li><strong>Юсьва:</strong> правый приток, давший имя селу Юсьва</li>
              </ul>
            </div>
          </article>

          <article class="nature-item">
            <img
              src="https://avatars.mds.yandex.net/i?id=00ce85fcb79e45084110cee0c7afee11_l-10246546-images-thumbs&n=13"
              alt="Тайга вдоль Иньвы"
              loading="lazy"
            />
            <div class="nature-content">
              <span class="stat">Лес</span>
              <h3>Тайга вдоль Иньвы</h3>
              <p>Бассейн Иньвы — это хвойные и смешанные леса, болота и луга. Лес остаётся источником промыслов: охота, сбор ягод и грибов, заготовка древесины.</p>
              <ul>
                <li><strong>Ягоды:</strong> клюква, морошка, голубика, брусника</li>
                <li><strong>Промыслы:</strong> охота, рыболовство, сбор грибов</li>
              </ul>
            </div>
          </article>

          <article class="nature-item">
            <img
              src="https://avatars.mds.yandex.net/i?id=84a1d2ec0b78b04bb824cec42d2198bb_l-5258229-images-thumbs&n=13"
              alt="Рыба в Иньве"
              loading="lazy"
            />
            <div class="nature-content">
              <span class="stat">Рыба</span>
              <h3>Что ловят в Иньве</h3>
              <p>Река и её старицы традиционно богаты рыбой. Рыболовство было одним из главных занятий жителей прибрежных деревень.</p>
              <ul>
                <li><strong>Виды:</strong> щука, окунь, лещ, язь, плотва</li>
                <li><strong>Значение:</strong> основа питания и промысла</li>
              </ul>
            </div>
          </article>

          <article class="nature-item">
            <img
              src="https://avatars.mds.yandex.net/i?id=fcad72c4618d50f4edd424cd9561704f_l-8251154-images-thumbs&n=13"
              alt="Города и сёла на Иньве"
              loading="lazy"
            />
            <div class="nature-content">
              <span class="stat">Населённые пункты</span>
              <h3>Города и сёла на Иньве</h3>
              <p>Иньва — ось расселения коми-пермяков. Вдоль реки и её притоков расположены города и сёла, где сохраняются язык и традиции.</p>
              <ul>
                <li><strong>Кудымкар</strong> — административный центр</li>
                <li><strong>Юсьва</strong> — село на одноимённой реке</li>
                <li><strong>Верх-Иньва</strong> — старинное село в верховьях</li>
              </ul>
            </div>
          </article>

          <article class="nature-item">
            <img
              src="https://avatars.mds.yandex.net/get-altay/7370029/2a00000182d039990a6033d21e03dde1f5bd/orig"
              alt="Заказники и памятники природы"
              loading="lazy"
            />
            <div class="nature-content">
              <span class="stat">Охрана природы</span>
              <h3>Заказники и памятники природы</h3>
              <p>В бассейне Иньвы есть особо охраняемые природные территории, где сохраняются таёжные массивы и редкие виды.</p>
              <ul>
                <li><strong>Заказник «Верхняя Иньва»</strong> — таёжные леса и болота</li>
                <li><strong>Кудымкарский бор</strong> — сосновый бор у города</li>
              </ul>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- ================= КУХНЯ ================= -->
    <section id="food" aria-labelledby="food-title">
      <div class="container">
        <h2 class="section-title" id="food-title">Кухня, которой нет в ресторанах</h2>
        <p class="section-sub">
          Простая, сытная еда из того, что даёт лес и поле. Восемь блюд,
          которые стоит знать, если хочешь понять коми-пермяцкий стол.
        </p>
        <div class="food-grid">
          <div class="food-item">
            <img src="https://avatars.mds.yandex.net/i?id=679481750bb5ca7ef2de3e96c07646c8_l-8285735-images-thumbs&n=13" />
            <div class="food-content">
              <h3>Пельняни</h3>
              <p>«Хлебное ухо» — пельмени с мясом, рыбой, картофелем или редькой. В старину их подавали на встрече со сватами.</p>
            </div>
          </div>
          <div class="food-item">
            <img src="https://avatars.mds.yandex.net/i?id=937e821bedf76692d2d9e257be5f8c91_l-5229607-images-thumbs&n=13" alt="Ырош — холодный грибной суп на квасе" loading="lazy" />
            <div class="food-content">
              <h3>Ырош</h3>
              <p>Холодный суп на овсяном квасе, коми-пермяцкая окрошка. В него добавляют сныть, зелень и овощи.</p>
            </div>
          </div>
          <div class="food-item">
            <img src="https://images.news.ru/photo/5a08b522-24d7-11f0-8960-ac1f6bad3ff4_1200.jpg" alt="Посикунчики — маленькие пирожки с мясом" loading="lazy" />
            <div class="food-content">
              <h3>Посикунчики</h3>
              <p>Маленькие жареные пирожки с мясной, рыбной или травяной начинкой. Формой напоминают крупные вареники.</p>
            </div>
          </div>
          <div class="food-item">
            <img src="https://avatars.mds.yandex.net/i?id=3db4880e12d768190abc08d162b01a0e4fc3b720-4256054-images-thumbs&n=13" alt="Шаньги — булочки с картофелем или сметаной" loading="lazy" />
            <div class="food-content">
              <h3>Шаньги</h3>
              <p>Булочки из дрожжевого теста с картофельной, сметанной, гороховой или крупяной начинкой.</p>
            </div>
          </div>
          <div class="food-item">
            <img src="https://avatars.mds.yandex.net/i?id=fd3ee8b6d1d16be75862ae63822e66bf_l-12623954-images-thumbs&n=13" />
            <div class="food-content">
              <h3>Черинянь</h3>
              <p>Праздничный открытый пирог с речной рыбой, запечённой целиком. Готовили на рукобитие — соглашение между семьями жениха и невесты.</p>
            </div>
          </div>
          <div class="food-item">
            <img src="https://avatars.mds.yandex.net/i?id=59799712689d609240d097725867429fd5b928e4-12509309-images-thumbs&n=13&n=13&w=230&h=230" alt="Тшакьяшид — грибной суп" loading="lazy" />
            <div class="food-content">
              <h3>Тшакьяшид</h3>
              <p>Традиционная грибовница из маслят, белых и подосиновиков с картофелем, луком и чесноком.</p>
            </div>
          </div>
          <div class="food-item">
            <img src="https://avatars.mds.yandex.net/i?id=4e3cad234fc165c1ed5ed02cc1a70938_l-5227935-images-thumbs&n=13" alt="Чукур — треугольный пирог с пшеном и мясом" loading="lazy" />
            <div class="food-content">
              <h3>Чукур</h3>
              <p>Сытный треугольный пирог из пшённой каши и мяса птицы. Удобная еда для дальней дороги или работы в лесу.</p>
            </div>
          </div>
          <div class="food-item">
            <img src="https://avatars.mds.yandex.net/i?id=c5044ced0bd37122b9b45c361dca3984_l-8497815-images-thumbs&n=13" alt="Шомашыд — щи с кислой заправкой" loading="lazy" />
            <div class="food-content">
              <h3>Шомашыд</h3>
              <p>Щи с овощами и кислой заправкой — овсяным квасом, простоквашей или сметаной. Одно из древнейших блюд коми-пермяцкого стола.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= ЯЗЫК ================= -->
    <section id="language" aria-labelledby="language-title">
      <div class="container">
        <h2 class="section-title" id="language-title">Язык, который звучит</h2>
        <p class="section-sub">
          Десять слов и фраз, которые можно услышать в быту. Они показывают,
          как язык живёт в повседневном общении — в приветствиях, прощаниях,
          благодарности и разговорах о еде.
        </p>
        <div class="lang-grid">
          <div class="lang-card">
            <span class="word">Видза олан!</span>
            <span class="meaning">Привет!</span>
            <span class="note">Буквально «здравствуй, живи»</span>
          </div>
          <div class="lang-card">
            <span class="word">Колян лун!</span>
            <span class="meaning">Добрый день!</span>
            <span class="note">Дневное приветствие</span>
          </div>
          <div class="lang-card">
            <span class="word">Асся!</span>
            <span class="meaning">Пока!</span>
            <span class="note">Неформальное прощание</span>
          </div>
          <div class="lang-card">
            <span class="word">Аттьӧ!</span>
            <span class="meaning">Спасибо!</span>
            <span class="note">Благодарность</span>
          </div>
          <div class="lang-card">
            <span class="word">Нянь</span>
            <span class="meaning">Хлеб</span>
            <span class="note">Символ богатства в доме</span>
          </div>
          <div class="lang-card">
            <span class="word">Чом</span>
            <span class="meaning">Избушка / кладовка</span>
            <span class="note">Так назвали пространство в Перми</span>
          </div>
          <div class="lang-card">
            <span class="word">Пельнянь</span>
            <span class="meaning">Пельмень</span>
            <span class="note">Буквально «хлебное ухо»</span>
          </div>
          <div class="lang-card">
            <span class="word">Ю</span>
            <span class="meaning">Вода</span>
            <span class="note">Основа жизни и граница между мирами</span>
          </div>
          <div class="lang-card">
            <span class="word">Вӧр</span>
            <span class="meaning">Лес</span>
            <span class="note">Место промысла и обитания Вӧрися</span>
          </div>
          <div class="lang-card">
            <span class="word">Керка</span>
            <span class="meaning">Дом / изба</span>
            <span class="note">Пространство, где живёт дух-покровитель</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= КУДА ПОЙТИ ================= -->
    <section id="places" aria-labelledby="places-title">
      <div class="container">
        <h2 class="section-title" id="places-title">Куда пойти и что посмотреть</h2>
        <p class="section-sub">
          Практический маршрут для тех, кто хочет прикоснуться к культуре
          не через учебник, а через место и людей.
        </p>
        <ul class="place-list">
          <li>
            <div>
              <h3>
                <a href="https://www.subbotin-permyak.com" target="_blank" rel="noopener noreferrer">
                  Коми-Пермяцкий краеведческий музей им. П.И. Субботина-Пермяка (Кудымкар)
                </a>
              </h3>
              <p>Экспозиция о мифологии, быте и природе округа. Адрес: ул. 8 Марта, 27.</p>
            </div>
          </li>
          <li>
            <div>
              <h3>
                <a href="https://www.culture.ru/institutes/11864/komi-permyackii-kraevedcheskii-muzei" target="_blank" rel="noopener noreferrer">
                  Программа «В гостях у коми-пермяков» (библиотека Горького, Пермь)
                </a>
              </h3>
              <p>Интерактивные встречи с языковой практикой и рассказами о быте и природе края.</p>
            </div>
          </li>
        </ul>
      </div>
    </section>

    <!-- ================= ВИКТОРИНА ================= -->
    <section id="quiz" aria-labelledby="quiz-title">
      <div class="container">
        <h2 class="section-title" id="quiz-title">Попробуй сам: викторина</h2>
        <p class="section-sub">Десять вопросов о мифологии, природе, кухне и языке. Проверьте, что запомнилось.</p>
        <div class="quiz" id="quizBox">
          <div class="quiz-progress" id="quizProgress">Вопрос 1 из 10</div>
          <div class="quiz-question" id="quizQuestion">Загрузка…</div>
          <div class="quiz-options" id="quizOptions"></div>
          <div class="quiz-feedback" id="quizFeedback"></div>
          <button class="quiz-next" id="quizNext" disabled>Следующий вопрос</button>
        </div>
      </div>
    </section>

  </main>

  <script>
    (function () {
      "use strict";

      const questions = [
        {
          question: "Как звали доброго демиурга, создателя верхнего мира в мифологии коми-пермяков?",
          options: ["Куль", "Ен", "Вӧрись", "Ойпель"],
          correct: 1,
          explanation: "Ен — добрый дух верхнего мира, создатель солнца, звёзд и людей. Куль — его антипод, хозяин нижнего мира."
        },
        {
          question: "Как коми-пермяки называли лешего?",
          options: ["Ваись", "Вӧрись", "Баняаёаээ", "Сюра-пеля"],
          correct: 1,
          explanation: "Вӧрись — леший, хозяин леса. Ваись — водяной, Баняаёаээ — банные духи."
        },
        {
          question: "На какой реке стоит Кудымкар — административный центр округа?",
          options: ["Кама", "Иньва", "Коса", "Обва"],
          correct: 1,
          explanation: "Кудымкар стоит на реке Иньва — правом притоке Камы, при впадении реки Кувы."
        },
        {
          question: "Какова длина реки Иньва?",
          options: ["127 км", "257 км", "357 км", "457 км"],
          correct: 1,
          explanation: "Длина Иньвы — 257 км, площадь бассейна — 5 920 км²."
        },
        {
          question: "Какое блюдо называют «коми-пермяцкой окрошкой»?",
          options: ["Пельняни", "Шаньги", "Посикунчики", "Ырош"],
          correct: 3,
          explanation: "Ырош — холодный суп на овсяном квасе, коми-пермяцкая окрошка."
        },
        {
          question: "Что такое «черинянь»?",
          options: ["Грибной суп", "Рыбный пирог", "Пельмени с редькой", "Картофельные шаньги"],
          correct: 1,
          explanation: "Черинянь — праздничный пирог с речной рыбой, запечённой целиком."
        },
        {
          question: "Что означает коми-пермяцкое слово «нянь»?",
          options: ["Вода", "Хлеб", "Лес", "Дом"],
          correct: 1,
          explanation: "«Нянь» — это хлеб. От него происходит слово «пельнянь» — «хлебное ухо»."
        },
        {
          question: "Как переводится коми-пермяцкое приветствие «Видза олан!»?",
          options: ["Добрый вечер", "Привет / здравствуй", "Спасибо", "До свидания"],
          correct: 1,
          explanation: "«Видза олан!» — приветствие, буквально «здравствуй, живи»."
        },
        {
          question: "Что означает слово «чом»?",
          options: ["Праздник", "Избушка или кладовка", "Песня", "Блюдо"],
          correct: 1,
          explanation: "«Чом» — охотничья избушка или кладовка. Так назвали культурное пространство в Перми."
        },
        {
          question: "Как по-коми-пермяцки будет «вода»?",
          options: ["Вӧр", "Керка", "Ю", "Нянь"],
          correct: 2,
          explanation: "«Ю» — вода. «Вӧр» — лес, «Керка» — дом, «Нянь» — хлеб."
        }
      ];

      const progressEl = document.getElementById("quizProgress");
      const questionEl = document.getElementById("quizQuestion");
      const optionsEl = document.getElementById("quizOptions");
      const feedbackEl = document.getElementById("quizFeedback");
      const nextBtn = document.getElementById("quizNext");

      let current = 0;
      let answered = false;
      let score = 0;

      function renderQuestion() {
        answered = false;
        const q = questions[current];

        progressEl.textContent = "Вопрос " + (current + 1) + " из " + questions.length;
        questionEl.textContent = q.question;
        feedbackEl.textContent = "";
        nextBtn.disabled = true;
        nextBtn.textContent = current === questions.length - 1 ? "Показать результат" : "Следующий вопрос";

        optionsEl.innerHTML = "";
        q.options.forEach(function (option, index) {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.textContent = option;
          btn.addEventListener("click", function () {
            handleAnswer(index, btn);
          });
          optionsEl.appendChild(btn);
        });
      }

      function handleAnswer(index, btn) {
        if (answered) return;
        answered = true;

        const q = questions[current];
        const buttons = optionsEl.querySelectorAll("button");

        buttons.forEach(function (b) { b.disabled = true; });

        if (index === q.correct) {
          btn.classList.add("correct");
          feedbackEl.textContent = "Верно! " + q.explanation;
          score++;
        } else {
          btn.classList.add("wrong");
          buttons[q.correct].classList.add("correct");
          feedbackEl.textContent = "Не совсем. " + q.explanation;
        }

        nextBtn.disabled = false;
      }

      nextBtn.addEventListener("click", function () {
        if (current < questions.length - 1) {
          current++;
          renderQuestion();
        } else {
          showResult();
        }
      });

      function showResult() {
        progressEl.textContent = "Викторина завершена";
        questionEl.textContent = "Ваш результат: " + score + " из " + questions.length;
        optionsEl.innerHTML = "";
        feedbackEl.textContent =
          score === questions.length
            ? "Отлично! Вы хорошо знаете культуру коми-пермяков."
            : "Спасибо за участие! Загляните в разделы выше, чтобы узнать больше.";
        nextBtn.disabled = true;
        nextBtn.textContent = "Готово";

        const restart = document.createElement("button");
        restart.type = "button";
        restart.className = "quiz-next";
        restart.textContent = "Пройти заново";
        restart.style.marginLeft = "10px";
        restart.addEventListener("click", function () {
          current = 0;
          score = 0;
          restart.remove();
          renderQuestion();
        });
        nextBtn.parentNode.insertBefore(restart, nextBtn.nextSibling);
      }

      renderQuestion();
    })();
  </script>
</body>
</html>
