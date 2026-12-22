<picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 880px)" srcset="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/cover-mobile.webp">
  <img src="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/cover.webp" width="100%" alt="Lucas Bissolotti, full stack developer. React and TypeScript; these days also automation with n8n and AI agents. Below, phone screens from three demos side by side: a booking chat on green, a payment reminder dashboard on blue and a burger shop menu on yellow.">
</picture>

<p align="center"><a href="mailto:lucasssbissolotti@gmail.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/lucas-bissolotti-069011272/"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://instagram.com/lucas_bissolotti"><b>Instagram</b></a><br>Demos use fictional data and are not client work. Interfaces in Portuguese.</p>

<a href="https://lucasbissolotti.github.io/agenda-zap/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 600px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 880px)" srcset="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/booking-mobile-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/booking-still.webp">
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 880px)" srcset="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/booking-mobile.webp">
    <img src="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/booking.webp" width="100%" alt="Booking by chat, a demo with fictional data. Books, moves and cancels without time clashes, and hands over to a person when needed. Rule-based, no language model. A client asks in Portuguese for a vet visit for a pet called Bidu, picks the first time offered, and the appointment appears on the calendar on Thursday 12/03 at 09:30.">
  </picture>
</a>
<p align="center"><a href="https://lucasbissolotti.github.io/agenda-zap/"><b>Open demo</b></a> · <a href="https://github.com/LucasBissolotti/agenda-zap">Code</a> · React, TypeScript, Zod</p>

<a href="https://lucasbissolotti.github.io/regua-cobranca-pix/">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 880px)" srcset="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/reminders-mobile.webp">
    <img src="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/reminders.webp" width="100%" alt="Pix reminders, a demo with fictional data. A spreadsheet goes in; today's queue comes out, each message with a code for Pix, Brazil's instant payment system. Same file again? Nothing is sent twice. Shows a queue entry 45 days overdue for R$ 1.234,56 and a QR code marked as a demonstration, not to be paid.">
  </picture>
</a>
<p align="center"><a href="https://lucasbissolotti.github.io/regua-cobranca-pix/"><b>Open demo</b></a> · <a href="https://github.com/LucasBissolotti/regua-cobranca-pix">Code</a> · React, TypeScript, Vite</p>

<a href="https://lucasbissolotti.github.io/pedidos-online-painel/">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 880px)" srcset="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/ordering-mobile.webp">
    <img src="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/ordering.webp" width="100%" alt="Online ordering, a demo with fictional data. Customers order on their phones and the shop follows each order on a board. Installs like an app. Shows a burger being customized on a phone, next to an order ticket with two burgers from the shop's board.">
  </picture>
</a>
<p align="center"><a href="https://lucasbissolotti.github.io/pedidos-online-painel/"><b>Open demo</b></a> · <a href="https://github.com/LucasBissolotti/pedidos-online-painel">Code</a> · Next.js, TypeScript, PostgreSQL</p>

<a href="https://aguia-web.vercel.app/">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 880px)" srcset="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/aguia-mobile.webp">
    <img src="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/aguia.webp" width="100%" alt="AGUIA, an accessibility plugin for Moodle, for people with visual impairments: contrast, color filters, text-to-speech, AI image descriptions. Graduation project, built with Matheus Bordinhão. Shows the plugin's accessibility menu, in Portuguese.">
  </picture>
</a>
<p align="center"><a href="https://aguia-web.vercel.app/"><b>Try it</b></a> · <a href="https://github.com/LucasBissolotti/aguiaplugin">Code</a> · PHP, JavaScript</p>

<details>
<summary><b>What is inside each one</b></summary>

- **Booking by chat.** The demo page includes a test with 58 conversations that also lists what the attendant gets wrong. It hands the chat to a person when asked, when it recognizes an urgent message or after two failures in a row.
- **Pix reminders.** Every notice is recorded before it goes out. Importing a statement file marks off who has paid.
- **Online ordering.** The demo keeps its data in your browser. The PostgreSQL row-level security rules are tested separately, and 200 random orders check that the TypeScript and SQL price calculations agree.
- **AGUIA.** Also has text size and spacing controls, a reading guide and a content magnifier. Image descriptions use Gemini.

Nothing is really sent or charged in the demos. All three are written in strict TypeScript, with unit, browser and accessibility tests that must pass before each deploy.

</details>

<p align="center"><b>TypeScript, React, Next.js, Node.js and PostgreSQL</b>, plus n8n and AI agents for automation.</p>

<details>
<summary><b>All languages and tools</b></summary>

- **Languages:** TypeScript, JavaScript, Python, PHP, Java, C#, C, C++, HTML, CSS
- **Web:** React, Next.js, Node.js, Django, Flask, Spring, .NET, Bootstrap
- **Data and cloud:** PostgreSQL, MySQL, Firebase, Azure
- **Automation and AI:** n8n, AI agents
- **Testing and delivery:** Vitest, Playwright, GitHub Actions
- **Tools:** Git, GitHub, GitLab, Linux, Figma, VS Code

</details>

<picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 880px)" srcset="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/about-mobile.webp">
  <img src="https://raw.githubusercontent.com/LucasBissolotti/LucasBissolotti/main/assets/about.webp" width="100%" alt="Surf, filmed from a drone. Away from work I also edit 4K video, experiment with AI image analysis and enjoy extreme sports. Bronze medal at IFOMAT, the IFSul Mathematics Olympiad.">
</picture>
