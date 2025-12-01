<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Global Youth Responsibility Alliance (GYRA)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta
    name="description"
    content="The Global Youth Responsibility Alliance GYRA is a cross regional youth initiative connecting Africa Europe and Asia to promote shared responsibility accountability climate justice and meaningful youth inclusion."
  />
  <style>
    :root {
      --primary: #123b67;
      --accent: #f28b3d;
      --accent-soft: #ffe4cc;
      --bg: #f7f8fb;
      --text: #1f2933;
      --muted: #6b7280;
      --card: #ffffff;
      --border: #e5e7eb;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
        sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .page {
      max-width: 1120px;
      margin: 0 auto;
      padding: 1.5rem;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0.75rem 0 1.5rem 0;
    }

    .logo-text {
      font-weight: 700;
      letter-spacing: 0.06em;
      font-size: 0.95rem;
      text-transform: uppercase;
      color: var(--primary);
    }

    nav a {
      margin-left: 1.25rem;
      font-size: 0.95rem;
      color: var(--muted);
    }

    nav a:hover {
      color: var(--primary);
    }

    .hero {
      display: grid;
      grid-template-columns: minmax(0, 3fr) minmax(0, 2.5fr);
      gap: 2rem;
      padding: 2rem 0 3rem 0;
      align-items: center;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.25rem 0.75rem;
      border-radius: 999px;
      background: var(--accent-soft);
      color: var(--primary);
      font-size: 0.8rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      margin-bottom: 1.25rem;
    }

    .hero-title {
      font-size: clamp(2.2rem, 3vw, 2.8rem);
      font-weight: 750;
      color: var(--primary);
      margin-bottom: 0.75rem;
    }

    .hero-subtitle {
      font-size: 1.02rem;
      color: var(--muted);
      max-width: 36rem;
      margin-bottom: 1.5rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-bottom: 1.5rem;
    }

    .btn-primary {
      background: var(--primary);
      color: white;
      padding: 0.7rem 1.4rem;
      border-radius: 999px;
      font-size: 0.95rem;
      border: none;
      cursor: pointer;
      transition: background 0.2s ease, transform 0.1s ease;
    }

    .btn-primary:hover {
      background: #0d2c4c;
      transform: translateY(-1px);
    }

    .btn-outline {
      background: transparent;
      color: var(--primary);
      padding: 0.7rem 1.4rem;
      border-radius: 999px;
      font-size: 0.95rem;
      border: 1px solid var(--primary);
      cursor: pointer;
      transition: background 0.2s ease, color 0.2s ease, transform 0.1s ease;
    }

    .btn-outline:hover {
      background: var(--primary);
      color: #ffffff;
      transform: translateY(-1px);
    }

    .hero-metadata {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 0.5rem;
    }

    .hero-visual {
      background: radial-gradient(circle at top, #d9e7ff, #ffffff);
      padding: 2rem 1.5rem;
      border-radius: 1.5rem;
      border: 1px solid var(--border);
    }

    .hero-globe {
      width: 100%;
      aspect-ratio: 4 / 3;
      border-radius: 1.25rem;
      background: conic-gradient(
        from 180deg,
        #123b67,
        #187c76,
        #f28b3d,
        #123b67
      );
      position: relative;
      overflow: hidden;
    }

    .hero-globe::before {
      content: "";
      position: absolute;
      inset: 14%;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 20%, #ffffff 0, #ffffff00 60%),
        radial-gradient(circle at 70% 70%, #ffffff 0, #ffffff00 60%);
      opacity: 0.45;
    }

    .hero-globe-grid {
      position: absolute;
      inset: 14%;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.4);
    }

    .hero-globe-grid::before,
    .hero-globe-grid::after {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: inherit;
      border: 1px dashed rgba(255, 255, 255, 0.35);
    }

    .hero-globe-grid::before {
      transform: rotate(25deg);
    }

    .hero-globe-grid::after {
      transform: rotate(-25deg);
    }

    .regions-pill {
      margin-top: 1rem;
      font-size: 0.8rem;
      color: var(--primary);
      background: rgba(255, 255, 255, 0.9);
      padding: 0.4rem 0.75rem;
      display: inline-flex;
      border-radius: 999px;
      border: 1px solid rgba(18, 59, 103, 0.12);
    }

    .regions-pill span {
      font-weight: 600;
      margin-right: 0.45rem;
    }

    section {
      padding: 2.5rem 0;
    }

    .section-heading {
      font-size: 1.4rem;
      font-weight: 650;
      color: var(--primary);
      margin-bottom: 0.3rem;
    }

    .section-subtitle {
      font-size: 0.95rem;
      color: var(--muted);
      max-width: 38rem;
      margin-bottom: 1.5rem;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 1.25rem;
    }

    .card {
      background: var(--card);
      border-radius: 1rem;
      border: 1px solid var(--border);
      padding: 1.25rem;
      height: 100%;
    }

    .card-title {
      font-size: 1rem;
      font-weight: 600;
      color: var(--primary);
      margin-bottom: 0.4rem;
    }

    .pill {
      display: inline-flex;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--muted);
      margin-bottom: 0.5rem;
    }

    .list {
      margin-top: 0.5rem;
      font-size: 0.92rem;
      color: var(--text);
    }

    .list li {
      margin-bottom: 0.25rem;
    }

    .two-column {
      display: grid;
      grid-template-columns: minmax(0, 1.3fr) minmax(0, 1fr);
      gap: 1.75rem;
      align-items: start;
    }

    .timeline {
      border-left: 2px solid var(--border);
      padding-left: 1.25rem;
      margin-top: 0.5rem;
    }

    .timeline-item {
      margin-bottom: 1rem;
      position: relative;
    }

    .timeline-item::before {
      content: "";
      position: absolute;
      width: 9px;
      height: 9px;
      border-radius: 999px;
      background: var(--accent);
      left: -1.6rem;
      top: 0.2rem;
    }

    .timeline-label {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--muted);
      margin-bottom: 0.15rem;
    }

    .timeline-title {
      font-size: 0.96rem;
      font-weight: 600;
      color: var(--primary);
    }

    .timeline-text {
      font-size: 0.9rem;
      color: var(--muted);
    }

    .cta-box {
      background: linear-gradient(
        135deg,
        rgba(18, 59, 103, 0.97),
        rgba(24, 124, 118, 0.95)
      );
      color: white;
      border-radius: 1.25rem;
      padding: 1.75rem 1.5rem;
      margin-top: 1.25rem;
    }

    .cta-title {
      font-size: 1.2rem;
      font-weight: 650;
      margin-bottom: 0.4rem;
    }

    .cta-text {
      font-size: 0.95rem;
      margin-bottom: 1rem;
      color: rgba(255, 255, 255, 0.9);
    }

    .cta-meta {
      font-size: 0.85rem;
      color: rgba(255, 255, 255, 0.85);
    }

    .cta-meta span {
      font-weight: 600;
    }

    .footer {
      border-top: 1px solid var(--border);
      padding: 1.25rem 0 0.75rem 0;
      margin-top: 1.5rem;
      font-size: 0.8rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .footer a {
      color: var(--muted);
      text-decoration: underline;
      text-decoration-thickness: 1px;
      text-underline-offset: 3px;
    }

    @media (max-width: 860px) {
      .hero {
        grid-template-columns: minmax(0, 1fr);
      }

      .hero-visual {
        order: -1;
      }

      .grid-3 {
        grid-template-columns: minmax(0, 1fr);
      }

      .two-column {
        grid-template-columns: minmax(0, 1fr);
      }

      header {
        flex-direction: column;
        align-items: flex-start;
        gap: 0.5rem;
      }

      nav {
        display: flex;
        flex-wrap: wrap;
        gap: 0.75rem;
        padding-bottom: 0.5rem;
      }

      nav a {
        margin-left: 0;
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <header>
      <div class="logo-text">Global Youth Responsibility Alliance</div>
      <nav>
        <a href="#about">About</a>
        <a href="#themes">Themes</a>
        <a href="#campaign">Campaign</a>
        <a href="#get-involved">Get involved</a>
      </nav>
    </header>

    <main>
      <!-- Hero -->
      <section class="hero">
        <div>
          <div class="hero-badge">
            Youth led global initiative
          </div>
          <h1 class="hero-title">
            Shared responsibility. Collective action.
          </h1>
          <p class="hero-subtitle">
            The Global Youth Responsibility Alliance brings together young leaders across
            Africa Europe and Asia who are committed to building fairer more accountable
            and more sustainable systems. We connect regional experiences and help turn
            youth perspectives into joint action.
          </p>

          <div class="hero-actions">
            <button class="btn-primary">
              Learn about the GYRA project
            </button>
            <button class="btn-outline">
              Join our virtual dialogue
            </button>
          </div>

          <div class="hero-metadata">
            A project under the AFS Youth Assembly Impact Network Fund, currently
            in a remote pilot phase with a focus on awareness youth engagement and
            cross regional collaboration.
          </div>
        </div>

        <div class="hero-visual">
          <div class="hero-globe">
            <div class="hero-globe-grid"></div>
          </div>
          <div class="regions-pill">
            <span>Regions</span> Africa · Europe · Asia
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about">
        <h2 class="section-heading">About GYRA</h2>
        <p class="section-subtitle">
          The Global Youth Responsibility Alliance was created by Impact Coordinators from
          Africa Europe and Asia who saw the same pattern in their regions. Many
          institutions have strong commitments on paper, but youth still feel the gap
          between promises and reality. GYRA is our way of closing that gap through
          honest conversation, shared learning, and collective responsibility.
        </p>

        <div class="two-column">
          <div>
            <div class="card">
              <div class="card-title">Our vision</div>
              <ul class="list">
                <li>A world where responsibility is not only a slogan but a shared practice.</li>
                <li>Partnerships between regions that are fair transparent and ethical.</li>
                <li>Climate action that protects the communities most affected.</li>
                <li>Youth treated as contributors to decisions rather than guests in the room.</li>
              </ul>
            </div>
          </div>
          <div>
            <div class="card">
              <div class="card-title">How we work</div>
              <ul class="list">
                <li>Remote first collaboration supported by the AFS Youth Assembly network.</li>
                <li>Storytelling digital campaigns and a youth led virtual dialogue.</li>
                <li>Co designed tools and resources for youth advocates.</li>
                <li>Longer term plans for micro projects and hybrid regional exchanges.</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Themes -->
      <section id="themes">
        <h2 class="section-heading">Core themes across regions</h2>
        <p class="section-subtitle">
          Our themes are rooted in international commitments that all three regions share,
          and in the implementation gaps that youth experience every day.
        </p>

        <div class="grid-3">
          <div class="card">
            <div class="pill">Europe</div>
            <div class="card-title">Corporate accountability and ethical partnerships</div>
            <p>
              Europe has strong frameworks for responsible business yet their application
              is uneven. This theme looks at how European corporate and institutional
              decisions affect communities in Africa and Asia and asks what ethical
              partnership really means in practice. Youth in Europe use this space to
              question how their region can match its global footprint to its values.
            </p>
          </div>

          <div class="card">
            <div class="pill">Asia</div>
            <div class="card-title">Climate justice as a shared responsibility</div>
            <p>
              Asia faces some of the most severe climate impacts while also driving
              much of the world’s economic growth and emissions. Youth across Asia
              are calling for just transitions, fair climate support and policies that
              protect vulnerable communities. This theme brings those perspectives
              forward and links them with peers in Africa and Europe.
            </p>
          </div>

          <div class="card">
            <div class="pill">Africa</div>
            <div class="card-title">Youth power and policy inclusion</div>
            <p>
              Africa has one of the youngest populations in the world and strong
              youth frameworks, yet many young people remain on the margins of
              policy decisions. This theme focuses on moving from symbolic youth
              participation to real influence by highlighting how African youth
              are already leading and how institutions can share decision making
              power more meaningfully.
            </p>
          </div>
        </div>
      </section>

      <!-- Campaign -->
      <section id="campaign">
        <h2 class="section-heading">Digital campaign</h2>
        <p class="section-subtitle">
          The GYRA awareness campaign uses simple clear content to speak about
          complex issues. It lives primarily on LinkedIn and is designed to reach
          youth networks, civil society and institutional audiences across all three regions.
        </p>

        <div class="two-column">
          <div>
            <h3 style="font-size:1rem;font-weight:600;color:var(--primary);margin-bottom:0.3rem;">
              What the campaign includes
            </h3>
            <div class="timeline">
              <div class="timeline-item">
                <div class="timeline-label">Europe</div>
                <div class="timeline-title">Corporate accountability carousel</div>
                <div class="timeline-text">
                  A multi slide post that breaks down what corporate responsibility
                  looks like, why it matters, and how partnerships can be more ethical.
                </div>
              </div>
              <div class="timeline-item">
                <div class="timeline-label">Asia</div>
                <div class="timeline-title">Climate justice video</div>
                <div class="timeline-text">
                  Short clips of young people across Asia sharing what climate justice
                  means to them and how shared responsibility should work in reality.
                </div>
              </div>
              <div class="timeline-item">
                <div class="timeline-label">Africa</div>
                <div class="timeline-title">Youth inclusion visual</div>
                <div class="timeline-text">
                  A bold single image post that speaks to the difference between
                  being visible in policy spaces and actually shaping decisions.
                </div>
              </div>
            </div>
          </div>

          <div>
            <div class="card">
              <div class="card-title">Our awareness goals</div>
              <p>
                With a modest budget, our aim is to reach youth and partners in each region
                while keeping the focus on quality and clarity of message.
              </p>
              <ul class="list">
                <li>Africa: between six thousand and ten thousand impressions.</li>
                <li>Asia: between four thousand five hundred and seven thousand impressions.</li>
                <li>Europe: between two thousand and four thousand impressions.</li>
              </ul>
              <p style="margin-top:0.5rem;font-size:0.9rem;color:var(--muted);">
                These numbers are estimates. The main indicator of success is not only
                reach, but whether youth feel seen and whether institutions start to
                engage with the questions we raise.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Dialogue -->
      <section id="dialogue">
        <h2 class="section-heading">GYRA virtual dialogue</h2>
        <p class="section-subtitle">
          The virtual dialogue is where the themes move from posts into conversation.
          It is a ninety minute online event that brings together youth from Africa
          Europe and Asia alongside invited experts and practitioners.
        </p>

        <div class="two-column">
          <div>
            <div class="card">
              <div class="card-title">What the dialogue explores</div>
              <ul class="list">
                <li>How corporate and institutional commitments translate into daily life.</li>
                <li>Where climate action feels fair and where it does not.</li>
                <li>What real youth influence could look like in different contexts.</li>
                <li>How regions can hold each other to a standard of shared responsibility.</li>
              </ul>
            </div>
          </div>
          <div>
            <div class="cta-box">
              <div class="cta-title">Join the conversation</div>
              <div class="cta-text">
                Youth participants will share their experiences, question existing
                structures and propose practical ideas. The event is designed as a
                listening space for partners and a speaking space for youth.
              </div>
              <div class="cta-meta">
                To express interest in the dialogue, contact us at
                <span>info@gyra-project.org</span> or through our LinkedIn page.
                Details on date and registration will be shared publicly once confirmed.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Get involved -->
      <section id="get-involved">
        <h2 class="section-heading">Get involved</h2>
        <p class="section-subtitle">
          GYRA grows through the contributions of many people. Whether you are an
          alum, a young leader, a practitioner or a partner organization, there are
          ways to connect with and support this work.
        </p>

        <div class="two-column">
          <div>
            <div class="card">
              <div class="card-title">For youth and alumni</div>
              <ul class="list">
                <li>Take part in the digital campaign by sharing your story or insight.</li>
                <li>Join the virtual dialogue and follow up conversations.</li>
                <li>Contribute ideas for future GYRA activities and micro projects.</li>
                <li>Use the GYRA space to connect with peers from other regions.</li>
              </ul>
            </div>
          </div>
          <div>
            <div class="card">
              <div class="card-title">For organizations and partners</div>
              <ul class="list">
                <li>Engage with GYRA as a thought partner or dialogue contributor.</li>
                <li>Support youth led research or community level initiatives.</li>
                <li>Explore opportunities for ethical partnerships that involve youth from design stage to evaluation.</li>
                <li>Invite GYRA representatives to share youth perspectives in relevant spaces.</li>
              </ul>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div>
        © <span id="year"></span> Global Youth Responsibility Alliance. All rights reserved.
      </div>
      <div>
        Contact: <a href="mailto:info@gyra-project.org">info@gyra-project.org</a>
      </div>
    </footer>
  </div>

  <script>
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>
</body>
</html>


