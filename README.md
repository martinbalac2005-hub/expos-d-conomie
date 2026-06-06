<!DOCTYPE html>
<html lang="fr">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>L'Économiste — Chapitre 8</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400;1,700&family=Source+Serif+4:ital,opsz,wght@0,8..60,300;0,8..60,400;0,8..60,600;1,8..60,300;1,8..60,400&family=DM+Mono:wght@400;500&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --ink: #0D0D0D;
            --paper: #F7F3EC;
            --cream: #EDE8DF;
            --red: #C8251A;
            --gold: #B8860B;
            --blue: #1A3A6B;
            --light-blue: #E8EEF7;
            --gray: #6B6B6B;
            --light-gray: #D4CFC7;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background: var(--paper);
            color: var(--ink);
            font-family: 'Source Serif 4', Georgia, serif;
            line-height: 1.6;
        }

        /* ── MASTHEAD ── */
        .masthead {
            background: var(--ink);
            color: var(--paper);
            text-align: center;
            padding: 12px 0 0;
            overflow: hidden;
        }

        .masthead-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 40px 12px;
            border-bottom: 1px solid #333;
            font-family: 'DM Mono', monospace;
            font-size: 11px;
            color: #888;
        }

        .masthead-title {
            font-family: 'Playfair Display', serif;
            font-size: clamp(38px, 7vw, 80px);
            font-weight: 900;
            letter-spacing: -2px;
            line-height: 1;
            color: var(--paper);
            text-transform: uppercase;
            padding: 20px 40px;
        }

        .masthead-title span {
            color: var(--red);
        }

        .masthead-subtitle {
            font-family: 'DM Mono', monospace;
            font-size: 12px;
            letter-spacing: 4px;
            color: #888;
            padding-bottom: 16px;
        }

        .masthead-stripe {
            height: 6px;
            background: linear-gradient(90deg, var(--red) 33%, var(--gold) 33%, var(--gold) 66%, var(--blue) 66%);
        }

        /* ── COVER ── */
        .cover-hero {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0;
            border-bottom: 2px solid var(--ink);
            min-height: 480px;
        }

        .cover-main {
            padding: 40px;
            border-right: 1px solid var(--light-gray);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .cover-tag {
            font-family: 'DM Mono', monospace;
            font-size: 11px;
            letter-spacing: 3px;
            color: var(--red);
            text-transform: uppercase;
            margin-bottom: 16px;
        }

        .cover-headline {
            font-family: 'Playfair Display', serif;
            font-size: clamp(28px, 4vw, 52px);
            font-weight: 900;
            line-height: 1.05;
            margin-bottom: 20px;
        }

        .cover-headline em {
            font-style: italic;
            color: var(--red);
        }

        .cover-deck {
            font-size: 16px;
            line-height: 1.7;
            color: #333;
            margin-bottom: 24px;
            flex: 1;
        }

        .cover-byline {
            font-family: 'DM Mono', monospace;
            font-size: 11px;
            color: var(--gray);
            border-top: 1px solid var(--light-gray);
            padding-top: 16px;
        }

        .cover-stats {
            background: var(--ink);
            padding: 40px;
            display: flex;
            flex-direction: column;
            gap: 0;
        }

        .cover-stats-title {
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            letter-spacing: 3px;
            color: #888;
            margin-bottom: 24px;
        }

        .stat-item {
            padding: 20px 0;
            border-bottom: 1px solid #2a2a2a;
            flex: 1;
        }

        .stat-item:last-child {
            border-bottom: none;
        }

        .stat-value {
            font-family: 'Playfair Display', serif;
            font-size: 52px;
            font-weight: 900;
            color: var(--gold);
            line-height: 1;
        }

        .stat-unit {
            font-family: 'Playfair Display', serif;
            font-size: 28px;
            font-weight: 700;
            color: var(--gold);
        }

        .stat-label {
            font-family: 'Source Serif 4', serif;
            font-size: 13px;
            color: #aaa;
            margin-top: 6px;
            line-height: 1.4;
        }

        /* ── DIVIDERS ── */
        .section-divider {
            display: flex;
            align-items: center;
            gap: 16px;
            padding: 18px 40px;
            background: var(--ink);
            color: var(--paper);
        }

        .section-num {
            font-family: 'DM Mono', monospace;
            font-size: 11px;
            color: var(--gold);
            letter-spacing: 2px;
        }

        .section-name {
            font-family: 'Playfair Display', serif;
            font-size: 18px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .section-line {
            flex: 1;
            height: 1px;
            background: #333;
        }

        /* ── LAYOUTS ── */
        .article-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 0;
            border-bottom: 2px solid var(--ink);
        }

        .article-main {
            padding: 40px;
            border-right: 1px solid var(--light-gray);
        }

        .article-sidebar {
            padding: 32px;
        }

        .three-col {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 0;
            border-bottom: 2px solid var(--ink);
        }

        .col-block {
            padding: 32px;
            border-right: 1px solid var(--light-gray);
        }

        .col-block:last-child {
            border-right: none;
        }

        .full-width {
            padding: 40px;
            border-bottom: 2px solid var(--ink);
        }

        .two-col-text {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
        }

        /* ── TYPOGRAPHY ── */
        .article-tag {
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            letter-spacing: 3px;
            color: var(--red);
            text-transform: uppercase;
            margin-bottom: 12px;
            display: block;
        }

        .article-h1 {
            font-family: 'Playfair Display', serif;
            font-size: clamp(22px, 3vw, 36px);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 16px;
        }

        .article-h2 {
            font-family: 'Playfair Display', serif;
            font-size: clamp(18px, 2vw, 26px);
            font-weight: 700;
            line-height: 1.2;
            margin-bottom: 12px;
        }

        .article-h3 {
            font-family: 'Playfair Display', serif;
            font-size: 16px;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .article-body {
            font-size: 15px;
            line-height: 1.75;
            color: #222;
            margin-bottom: 14px;
        }

        .pull-quote {
            font-family: 'Playfair Display', serif;
            font-size: 21px;
            font-style: italic;
            font-weight: 700;
            line-height: 1.3;
            color: var(--blue);
            border-left: 4px solid var(--red);
            padding: 12px 20px;
            margin: 24px 0;
        }

        .definition-box {
            background: var(--light-blue);
            border-left: 4px solid var(--blue);
            padding: 16px 20px;
            margin: 14px 0;
            border-radius: 0 4px 4px 0;
        }

        .definition-box strong {
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            letter-spacing: 2px;
            color: var(--blue);
            display: block;
            margin-bottom: 6px;
        }

        .definition-box p {
            font-size: 14px;
            line-height: 1.65;
            color: #222;
        }

        .warn-box {
            background: #FFF3F3;
            border-left: 4px solid var(--red);
            padding: 16px 20px;
            margin: 14px 0;
        }

        .warn-box strong {
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            letter-spacing: 2px;
            color: var(--red);
            display: block;
            margin-bottom: 6px;
        }

        .green-box {
            background: #F0F8F0;
            border-left: 4px solid #1A7A4A;
            padding: 16px 20px;
            margin: 14px 0;
        }

        .green-box strong {
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            letter-spacing: 2px;
            color: #1A7A4A;
            display: block;
            margin-bottom: 6px;
        }

        .source-note {
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            color: var(--gray);
            margin-top: 10px;
            padding-top: 8px;
            border-top: 1px solid var(--light-gray);
        }

        .inline-stat {
            text-align: center;
            padding: 18px 16px;
            background: var(--cream);
            border: 1px solid var(--light-gray);
            margin: 12px 0;
        }

        .inline-stat .val {
            font-family: 'Playfair Display', serif;
            font-size: 40px;
            font-weight: 900;
            color: var(--ink);
            line-height: 1;
        }

        .inline-stat .lbl {
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            color: var(--gray);
            letter-spacing: 1px;
            margin-top: 4px;
        }

        .chart-wrap {
            background: var(--cream);
            border: 1px solid var(--light-gray);
            padding: 16px;
            margin: 14px 0;
        }

        .chart-title {
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            letter-spacing: 2px;
            color: var(--gray);
            text-transform: uppercase;
            margin-bottom: 8px;
        }

        canvas {
            width: 100% !important;
        }

        .dropcap::first-letter {
            font-family: 'Playfair Display', serif;
            font-size: 60px;
            font-weight: 900;
            float: left;
            line-height: 0.8;
            margin-right: 8px;
            margin-top: 8px;
            color: var(--red);
        }

        .type-card {
            border: 1px solid var(--light-gray);
            padding: 20px;
            margin-bottom: 12px;
            position: relative;
        }

        .type-card-num {
            position: absolute;
            top: -1px;
            right: 12px;
            background: var(--ink);
            color: var(--gold);
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            padding: 2px 8px;
            letter-spacing: 2px;
        }

        .type-card-name {
            font-family: 'Playfair Display', serif;
            font-size: 18px;
            font-weight: 700;
            color: var(--blue);
            margin-bottom: 6px;
        }

        .type-card-def {
            font-size: 13px;
            color: #333;
            line-height: 1.55;
            margin-bottom: 8px;
        }

        .type-card-marc {
            font-size: 12px;
            font-style: italic;
            color: var(--red);
            border-top: 1px dashed var(--light-gray);
            padding-top: 8px;
        }

        .type-card-remedy {
            font-size: 12px;
            color: #1A7A4A;
            margin-top: 4px;
        }

        .policy-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0;
            border: 2px solid var(--ink);
            margin: 16px 0;
        }

        .policy-col {
            padding: 20px;
        }

        .policy-col:first-child {
            border-right: 2px solid var(--ink);
        }

        .policy-header {
            font-family: 'Playfair Display', serif;
            font-size: 16px;
            font-weight: 900;
            margin-bottom: 14px;
            padding-bottom: 10px;
            border-bottom: 3px solid;
        }

        .policy-col:first-child .policy-header {
            color: var(--blue);
            border-color: var(--blue);
        }

        .policy-col:last-child .policy-header {
            color: var(--red);
            border-color: var(--red);
        }

        .policy-row {
            font-size: 13px;
            padding: 8px 0;
            border-bottom: 1px solid var(--light-gray);
            line-height: 1.4;
        }

        .policy-row:last-child {
            border-bottom: none;
        }

        .policy-row-label {
            font-family: 'DM Mono', monospace;
            font-size: 9px;
            letter-spacing: 1px;
            color: var(--gray);
            display: block;
            margin-bottom: 2px;
        }

        .debate-table {
            width: 100%;
            border-collapse: collapse;
            margin: 16px 0;
        }

        .debate-table thead tr th {
            padding: 12px 16px;
            font-family: 'DM Mono', monospace;
            font-size: 11px;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .debate-table thead tr th:first-child {
            background: var(--red);
            color: white;
        }

        .debate-table thead tr th:last-child {
            background: var(--blue);
            color: white;
        }

        .debate-table tbody tr td {
            padding: 12px 16px;
            font-size: 13px;
            line-height: 1.55;
            vertical-align: top;
            border-bottom: 1px solid var(--light-gray);
        }

        .debate-table tbody tr td:first-child {
            background: #FFF3F3;
            font-style: italic;
            border-right: 2px solid var(--red);
        }

        .debate-table tbody tr td:last-child {
            background: #F0F4FB;
        }

        .notion-tag {
            display: inline-block;
            margin-top: 6px;
            font-family: 'DM Mono', monospace;
            font-size: 9px;
            letter-spacing: 1px;
            padding: 2px 6px;
            border-radius: 2px;
        }

        .notion-tag-red {
            background: #FFDEDE;
            color: var(--red);
        }

        .notion-tag-blue {
            background: #D6E4F0;
            color: var(--blue);
        }

        .biblio {
            background: var(--ink);
            color: var(--paper);
            padding: 40px;
        }

        .biblio-title {
            font-family: 'Playfair Display', serif;
            font-size: 22px;
            font-weight: 900;
            margin-bottom: 24px;
            padding-bottom: 12px;
            border-bottom: 1px solid #333;
            color: var(--gold);
        }

        .biblio-item {
            font-family: 'DM Mono', monospace;
            font-size: 11px;
            color: #bbb;
            padding: 8px 0;
            border-bottom: 1px solid #222;
            line-height: 1.5;
        }

        .biblio-cols {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0 40px;
        }

        .footer {
            background: var(--ink);
            color: #555;
            text-align: center;
            padding: 16px;
            font-family: 'DM Mono', monospace;
            font-size: 10px;
            letter-spacing: 2px;
            border-top: 3px solid var(--gold);
        }
    </style>
</head>

<body>

    <!-- MASTHEAD -->
    <div class="masthead">
        <div class="masthead-top">
            <span>ÉCONOMIE </span>
            <span>JUIN 2026 · NUMÉRO SPÉCIAL</span>
            <span id="el-auteurs-top">Martin &amp; Florian</span>
        </div>
        <div class="masthead-title">L'ÉCO<span>NOMISTE</span></div>
        <div class="masthead-subtitle">REVUE D'ÉCONOMIE - ÉDITION SPÉCIALE CHOMAGE, MARCHE DU TRAVAIL &amp; POLITIQUE D'EMPLOI</div>
        <div class="masthead-stripe"></div>
    </div>

    <!-- COVER -->
    <div class="cover-hero">
        <div class="cover-main">
            <div>
                <div class="cover-tag">À LA UNE — DOSSIER SPÉCIAL</div>
                <h1 class="cover-headline" id="el-headline">« Licencié<br>pour cause<br>de <em>robot</em> »</h1>
                <p class="cover-deck" id="el-deck">Marc a 45 ans. Trente ans sur la même chaîne de montage. Un matin, il reçoit une lettre : son poste n'existe plus. En face de lui, un ministre qui défend sa politique de l'emploi. Ce numéro, on a voulu comprendre — vraiment — ce que ça veut dire, le chômage. Avec les chiffres, les théories, et le grand débat.</p>
            </div>
            <div class="cover-byline">SOURCES : INSEE · BANQUE DE FRANCE · CITÉCO · MINISTÈRE DE L'ÉCONOMIE · DG TRÉSOR</div>
        </div>
        <div class="cover-stats">
            <div class="cover-stats-title">FRANCE — CHIFFRES CLÉS 2025–2026</div>
            <div class="stat-item">
                <div class="stat-value" id="el-stat1-val">8,1<span class="stat-unit">%</span></div>
                <div class="stat-label" id="el-stat1-lbl">Taux de chômage BIT au T1 2026 — soit 2,6 millions de personnes (INSEE)</div>
            </div>
            <div class="stat-item">
                <div class="stat-value" id="el-stat2-val">19,8<span class="stat-unit">%</span></div>
                <div class="stat-label" id="el-stat2-lbl">Chômage des 15–24 ans en 2025 — le groupe le plus touché (INSEE)</div>
            </div>
            <div class="stat-item">
                <div class="stat-value" id="el-stat3-val">6,4<span class="stat-unit">M</span></div>
                <div class="stat-label" id="el-stat3-lbl">Millions d'inscrits à France Travail toutes catégories (A–E)</div>
            </div>
        </div>
    </div>

    <!-- SOMMAIRE -->
    <div class="section-divider"><span class="section-num">SOMMAIRE</span><span class="section-line"></span></div>
    <div style="display:grid;grid-template-columns:1fr 1fr;border-bottom:2px solid var(--ink);">
        <div style="padding:32px;border-right:1px solid var(--light-gray);">
            <div style="background:var(--ink);color:var(--paper);padding:24px;">
                <div style="font-family:'DM Mono',monospace;font-size:10px;letter-spacing:3px;color:var(--gold);margin-bottom:16px;">AU SOMMAIRE</div>
                <div style="display:flex;flex-direction:column;gap:0;">
                    <div style="display:flex;gap:12px;padding:8px 0;border-bottom:1px solid #2a2a2a;font-size:13px;"><span style="font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);min-width:20px;">01</span><span>Le marché du travail — un marché pas comme les autres</span></div>
                    <div style="display:flex;gap:12px;padding:8px 0;border-bottom:1px solid #2a2a2a;font-size:13px;"><span style="font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);min-width:20px;">02</span><span>Chômage : définitions, mesures, évolution</span></div>
                    <div style="display:flex;gap:12px;padding:8px 0;border-bottom:1px solid #2a2a2a;font-size:13px;"><span style="font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);min-width:20px;">03</span><span>Caractéristiques du chômage en France</span></div>
                    <div style="display:flex;gap:12px;padding:8px 0;border-bottom:1px solid #2a2a2a;font-size:13px;"><span style="font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);min-width:20px;">04</span><span>Politiques actives vs politiques passives</span></div>
                    <div style="display:flex;gap:12px;padding:8px 0;border-bottom:1px solid #2a2a2a;font-size:13px;"><span style="font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);min-width:20px;">05</span><span>Les influences sur le salaire</span></div>
                    <div style="display:flex;gap:12px;padding:8px 0;border-bottom:1px solid #2a2a2a;font-size:13px;"><span style="font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);min-width:20px;">06</span><span>Les trois types de chômage décryptés</span></div>
                    <div style="display:flex;gap:12px;padding:8px 0;border-bottom:1px solid #2a2a2a;font-size:13px;"><span style="font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);min-width:20px;">07</span><span>Dysfonctionnements du marché du travail</span></div>
                    <div style="display:flex;gap:12px;padding:8px 0;font-size:13px;"><span style="font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);min-width:20px;">08</span><span>Le Grand Débat — Marc vs le Ministre</span></div>
                </div>
            </div>
        </div>
        <div style="padding:32px;">
            <span class="article-tag">ÉDITORIAL</span>
            <h2 class="article-h2">Pourquoi ce numéro ?</h2>
            <p class="article-body dropcap">On entend parler du chômage tous les jours — à la radio, au journal, dans les discours politiques. Mais, honnêtement, est-ce qu'on comprend vraiment de quoi il s'agit ? Pas sûr. C'est exactement pour ça qu'on a voulu faire ce numéro.</p>
            <p class="article-body">2,6 millions de personnes. C'est le nombre de personnes qui se lèvent le matin sans savoir comment ils vont payer leur loyer à la fin du mois. Des personnes qui envoient des CV sans réponse, qui attendent un coup de fil qui ne vient pas. Le chômage, on en parle comme d'un pourcentage, mais c'est surtout ça. </p>
            <div class="pull-quote">« Le travail, c'est un marché — mais pas comme les autres. »<br><small style="font-size:14px;color:var(--gray);">— Citéco / Banque de France</small></div>
        </div>
    </div>

    <!-- P1 : MARCHÉ DU TRAVAIL -->
    <div class="section-divider"><span class="section-num">PARTIE 01</span><span class="section-line"></span><span class="section-name">Le Marché du Travail</span></div>
    <div class="article-grid">
        <div class="article-main">
            <span class="article-tag">Fondamentaux</span>
            <h1 class="article-h1">Un marché « plein d'autres choses »</h1>
            <p class="article-body dropcap">Sur le marché du travail, c'est un peu l'inverse du marché des biens classique. Ici, ce sont les travailleurs qui offrent leur force de travail, et les entreprises qui la demandent. Simple en théorie — mais en pratique, ça coince souvent.</p>
            <p class="article-body">Ce marché a quatre grandes spécificités qui le rendent très particulier :</p>
            <div class="definition-box"><strong>GÉOGRAPHIQUE</strong>
                <p>Les gens ne déménagent pas facilement pour un emploi. La famille, le loyer, la région — tout cela crée des déséquilibres locaux. Il peut y avoir du chômage à Mulhouse et des offres non pourvues à Paris en même temps.</p>
            </div>
            <div class="definition-box"><strong>PROFESSIONNELLE</strong>
                <p>Les compétences ne sont pas interchangeables du jour au lendemain. Un ouvrier spécialisé dans la métallurgie ne peut pas devenir infirmier en deux semaines. C'est le problème du <em>mismatch</em>.</p>
            </div>
            <div class="definition-box"><strong>PRIX D'ÉQUILIBRE</strong>
                <p>Le salaire ne s'ajuste pas librement comme le prix d'une tomate sur un marché. Le SMIC bloque la descente en dessous de 1 801,80 €/mois brut (2025). Les conventions collectives fixent d'autres planchers selon les branches.</p>
            </div>
            <div class="definition-box"><strong>JURIDIQUE</strong>
                <p>L'employeur ne fait pas ce qu'il veut. Le Code du travail encadre tout : durée, congés, licenciements. Ce cadre protège les salariés et, selon les économistes libéraux, complique parfois l'embauche.</p>
            </div>
            <p class="source-note">Source : Citéco – Le marché du travail (citeco.fr) | Banque de France / Universcience</p>
            <h2 class="article-h2" style="margin-top:28px;">La structure de l'emploi</h2>
            <p class="article-body">Depuis 50 ans, la France s'est tertiaririsée à toute vitesse. L'industrie pèse de moins en moins, les services de plus en plus. Aujourd'hui, 77 % des emplois sont dans le secteur tertiaire.</p>
            <div class="chart-wrap">
                <div class="chart-title">Structure de l'emploi par secteur (France, 2024) — Source : INSEE</div><canvas id="chartSecteur" height="130"></canvas>
            </div>
            <h2 class="article-h2" style="margin-top:24px;">CDI, CDD, CTT : ce que ça change vraiment</h2>
            <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;margin:16px 0;">
                <div style="border:2px solid var(--blue);padding:14px;text-align:center;">
                    <div style="font-family:'Playfair Display',serif;font-size:28px;font-weight:900;color:var(--blue);">CDI</div>
                    <div style="font-size:12px;color:var(--gray);margin-top:6px;line-height:1.4;">La norme légale. Protection forte. Les libéraux y voient un frein à l'embauche (peur du coût du licenciement).</div>
                </div>
                <div style="border:2px solid var(--gold);padding:14px;text-align:center;">
                    <div style="font-family:'Playfair Display',serif;font-size:28px;font-weight:900;color:var(--gold);">CDD</div>
                    <div style="font-size:12px;color:var(--gray);margin-top:6px;line-height:1.4;">Durée limitée, motif précis. Flexible pour l'entreprise — précaire pour le salarié. Frein à l'accès au logement et au crédit.</div>
                </div>
                <div style="border:2px solid var(--red);padding:14px;text-align:center;">
                    <div style="font-family:'Playfair Display',serif;font-size:28px;font-weight:900;color:var(--red);">CTT</div>
                    <div style="font-size:12px;color:var(--gray);margin-top:6px;line-height:1.4;">Intérim. Variable d'ajustement conjoncturel. Monte en période de croissance, dégringole en crise.</div>
                </div>
            </div>
            <p class="source-note">Source : economie.gouv.fr – Dico de l'éco (economie.gouv.fr/facileco)</p>
        </div>
        <div class="article-sidebar">
            <span class="article-tag">Indicateurs clés</span>
            <h3 class="article-h3">Population active</h3>
            <div class="inline-stat">
                <div class="val">31 M</div>
                <div class="lbl">DE PERSONNES ACTIVES EN FRANCE</div>
            </div>
            <div style="margin:16px 0;">
                <div style="display:flex;justify-content:space-between;margin-bottom:6px;font-size:13px;"><span>Taux d'activité</span><strong>74 %</strong></div>
                <div style="background:var(--light-gray);height:8px;">
                    <div style="width:74%;background:var(--blue);height:8px;"></div>
                </div>
                <div style="display:flex;justify-content:space-between;margin:10px 0 6px;font-size:13px;"><span>Taux d'emploi</span><strong>69,5 %</strong></div>
                <div style="background:var(--light-gray);height:8px;">
                    <div style="width:69.5%;background:var(--gold);height:8px;"></div>
                </div>
                <div style="display:flex;justify-content:space-between;margin:10px 0 6px;font-size:13px;"><span>Taux de chômage</span><strong>8,1 %</strong></div>
                <div style="background:var(--light-gray);height:8px;">
                    <div style="width:8.1%;background:var(--red);height:8px;"></div>
                </div>
            </div>
            <p class="source-note">Source : INSEE — Enquête Emploi T1 2026</p>
            <div style="margin-top:24px;">
                <div class="definition-box"><strong>LE SMIC EN 2025</strong>
                    <p><strong>1 801,80 €</strong> brut/mois. Soit 12,13 €/heure. Environ <strong>3 millions</strong> de salariés directement concernés. Revalorisé chaque année selon l'inflation.</p>
                </div>
            </div>
            <div style="margin-top:16px;">
                <h3 class="article-h3">Ce qui détermine le salaire</h3>
                <div style="font-size:13px;line-height:1.7;color:#333;">
                    <p style="margin-bottom:6px;"><strong style="color:var(--blue);">• SMIC</strong> — plancher légal non négociable</p>
                    <p style="margin-bottom:6px;"><strong style="color:var(--blue);">• Négociations collectives</strong> — syndicats et patronat par branche</p>
                    <p style="margin-bottom:6px;"><strong style="color:var(--blue);">• Qualification</strong> — compétence rare = salaire élevé</p>
                    <p><strong style="color:var(--blue);">• Taille de l'entreprise</strong> — les grandes paient mieux</p>
                </div>
                <p class="source-note">Source : Trésor-Éco n°236</p>
            </div>
        </div>
    </div>

    <!-- P2 : CHÔMAGE -->
    <div class="section-divider"><span class="section-num">PARTIE 02</span><span class="section-line"></span><span class="section-name">Le Chômage — Définitions &amp; Mesures</span></div>
    <div class="full-width">
        <div class="two-col-text">
            <div>
                <span class="article-tag">Définition officielle</span>
                <h1 class="article-h1">C'est quoi, un chômeur — vraiment ?</h1>
                <p class="article-body dropcap">La définition officielle du Bureau international du travail (BIT) est plus stricte qu'on ne le croit. Il faut répondre à trois critères en même temps. Si l'un manque, on n'est pas "officiellement" chômeur — même si on n'a pas de travail.</p>
                <div style="border:3px solid var(--ink);padding:20px;margin:16px 0;">
                    <div style="font-family:'DM Mono',monospace;font-size:10px;letter-spacing:3px;color:var(--red);margin-bottom:16px;">3 CRITÈRES — TOUS OBLIGATOIRES</div>
                    <div style="display:flex;flex-direction:column;gap:12px;">
                        <div style="display:flex;gap:16px;align-items:flex-start;">
                            <div style="font-family:'Playfair Display',serif;font-size:30px;font-weight:900;color:var(--red);line-height:1;min-width:36px;">1</div>
                            <div><strong>Sans emploi</strong><br><span style="font-size:13px;color:#444;">Zéro heure travaillée pendant la semaine de référence.</span></div>
                        </div>
                        <div style="display:flex;gap:16px;align-items:flex-start;">
                            <div style="font-family:'Playfair Display',serif;font-size:30px;font-weight:900;color:var(--red);line-height:1;min-width:36px;">2</div>
                            <div><strong>Disponible</strong><br><span style="font-size:13px;color:#444;">Prêt à prendre un emploi dans les 2 semaines.</span></div>
                        </div>
                        <div style="display:flex;gap:16px;align-items:flex-start;">
                            <div style="font-family:'Playfair Display',serif;font-size:30px;font-weight:900;color:var(--red);line-height:1;min-width:36px;">3</div>
                            <div><strong>En recherche active</strong><br><span style="font-size:13px;color:#444;">Au moins une démarche concrète dans les 4 dernières semaines (CV envoyé, inscription France Travail, entretien...).</span></div>
                        </div>
                    </div>
                </div>
                <p class="source-note">Source : economie.gouv.fr – Dico de l'éco | INSEE – Méthode BIT</p>
            </div>
            <div>
                <span class="article-tag">40 ans d'histoire</span>
                <h2 class="article-h2">L'évolution du taux de chômage</h2>
                <div class="chart-wrap">
                    <div class="chart-title">Taux de chômage en France, 1975–2026 (%) — Source : INSEE</div><canvas id="chartEvo" height="200"></canvas>
                </div>
                <div class="warn-box"><strong>LE HALO DU CHÔMAGE</strong>
                    <p style="font-size:13px;">Environ <strong>1,5 million de personnes supplémentaires</strong> sont dans la zone grise — découragées, non disponibles, ou en sous-emploi subi. Le "vrai" chômage dépasse largement 10 %.</p>
                </div>
                <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:16px;">
                    <div style="background:var(--ink);color:var(--paper);padding:16px;">
                        <div style="font-family:'DM Mono',monospace;font-size:9px;color:#888;margin-bottom:6px;">MESURE INSEE / BIT</div>
                        <div style="font-family:'Playfair Display',serif;font-size:24px;font-weight:900;color:var(--gold);">2,6 M</div>
                        <div style="font-size:12px;color:#aaa;margin-top:4px;">Comparaisons internationales · T1 2026</div>
                    </div>
                    <div style="background:var(--cream);border:1px solid var(--light-gray);padding:16px;">
                        <div style="font-family:'DM Mono',monospace;font-size:9px;color:var(--gray);margin-bottom:6px;">MESURE FRANCE TRAVAIL</div>
                        <div style="font-family:'Playfair Display',serif;font-size:24px;font-weight:900;color:var(--ink);">6,4 M</div>
                        <div style="font-size:12px;color:var(--gray);margin-top:4px;">Toutes catégories A–E · 2025</div>
                    </div>
                </div>
                <p class="source-note">Source : INSEE – Informations rapides n°34 (T4 2025) | INSEE – Essentiel sur le chômage 2025</p>
            </div>
        </div>
    </div>

    <!-- P3 : CARACTÉRISTIQUES -->
    <div class="section-divider"><span class="section-num">PARTIE 03</span><span class="section-line"></span><span class="section-name">Caractéristiques du Chômage en France</span></div>
    <div class="article-grid">
        <div class="article-main">
            <span class="article-tag">Qui est le plus touché ?</span>
            <h1 class="article-h1">Le chômage ne frappe pas tout le monde pareil</h1>
            <p class="article-body">C'est peut-être l'une des choses les plus importantes à comprendre : le chômage est profondément inégalitaire. Un jeune sans diplôme a un risque de chômage quatre fois supérieur à un cadre de 40 ans. Ces écarts ne sont pas des accidents, ils reflètent des logiques économiques précises.</p>
            <div class="chart-wrap">
                <div class="chart-title">Taux de chômage par groupe (France, 2025) — Source : INSEE</div><canvas id="chartGroupes" height="200"></canvas>
            </div>
            <h2 class="article-h2" style="margin-top:24px;">France Travail : l'opérateur public de l'emploi</h2>
            <p class="article-body">En janvier 2024, Pôle emploi est devenu <strong>France Travail</strong>. Le changement de nom accompagne un changement de philosophie : aller vers les gens, pas seulement attendre qu'ils s'inscrivent. Sa triple mission reste : accompagner, former, indemniser.</p>
            <p class="article-body">La loi Plein Emploi (2025) a rendu l'inscription automatique pour les bénéficiaires du RSA. Résultat : les chiffres gonflent, mais l'objectif est d'activer des personnes longtemps éloignées du marché du travail.</p>
            <p class="source-note">Source : economie.gouv.fr – Pôle emploi devient France Travail (2024)</p>
        </div>
        <div class="article-sidebar">
            <span class="article-tag">Le BIT</span>
            <h3 class="article-h3">Bureau international du travail</h3>
            <div class="definition-box"><strong>QUI EST LE BIT ?</strong>
                <p>Agence de l'ONU, créée en 1919, basée à Genève. Il fixe les normes internationales du travail. Sa définition du chômage est utilisée par tous les pays membres de l'OCDE, ce qui permet de comparer la France avec l'Allemagne, les USA, le Japon...</p>
            </div>
            <div style="margin-top:20px;"><span class="article-tag">Chômage par âge — 2025</span>
                <div style="margin-top:12px;display:flex;flex-direction:column;gap:10px;">
                    <div>
                        <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px;"><span>15–24 ans</span><strong style="color:var(--red);">19,8 %</strong></div>
                        <div style="background:var(--light-gray);height:10px;">
                            <div style="width:100%;background:var(--red);height:10px;"></div>
                        </div>
                    </div>
                    <div>
                        <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px;"><span>25–49 ans</span><strong style="color:var(--gold);">6,9 %</strong></div>
                        <div style="background:var(--light-gray);height:10px;">
                            <div style="width:35%;background:var(--gold);height:10px;"></div>
                        </div>
                    </div>
                    <div>
                        <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px;"><span>50 ans et +</span><strong style="color:var(--blue);">5,0 %</strong></div>
                        <div style="background:var(--light-gray);height:10px;">
                            <div style="width:25%;background:var(--blue);height:10px;"></div>
                        </div>
                    </div>
                    <div>
                        <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px;"><span>Sans diplôme</span><strong style="color:var(--red);">~18 %</strong></div>
                        <div style="background:var(--light-gray);height:10px;">
                            <div style="width:91%;background:var(--red);height:10px;opacity:0.6;"></div>
                        </div>
                    </div>
                </div>
            </div>
            <p class="source-note">Source : INSEE – Essentiel sur le chômage 2025</p>
        </div>
    </div>

    <!-- P4 : POLITIQUES -->
    <div class="section-divider"><span class="section-num">PARTIE 04</span><span class="section-line"></span><span class="section-name">Politiques Actives vs Politiques Passives</span></div>
    <div class="full-width">
        <span class="article-tag">Les outils de l'État</span>
        <h1 class="article-h1" style="max-width:600px;">Deux façons très différentes de répondre au chômage</h1>
        <div class="policy-grid">
            <div class="policy-col">
                <div class="policy-header">🔵 Politiques PASSIVES</div>
                <div class="policy-row"><span class="policy-row-label">OBJECTIF</span>Protéger le revenu du chômeur · Soutenir la consommation pour éviter la récession</div>
                <div class="policy-row"><span class="policy-row-label">EXEMPLES</span>ARE · RSA · Chômage partiel · Allocation Spécifique de Solidarité (ASS)</div>
                <div class="policy-row"><span class="policy-row-label">LOGIQUE THÉORIQUE</span>Keynésienne — si les gens n'ont plus de revenu, ils consomment moins, les entreprises vendent moins, et le chômage s'aggrave</div>
                <div class="policy-row"><span class="policy-row-label">EXEMPLE CONCRET</span>Chômage partiel Covid-19 : l'État prend en charge les salaires pour éviter une vague de licenciements</div>
                <div class="policy-row"><span class="policy-row-label">LIMITE</span>Coût budgétaire élevé · Risque de désincitation à chercher un emploi</div>
            </div>
            <div class="policy-col">
                <div class="policy-header">🔴 Politiques ACTIVES</div>
                <div class="policy-row"><span class="policy-row-label">OBJECTIF</span>Faciliter le retour à l'emploi · Réduire le chômage structurel</div>
                <div class="policy-row"><span class="policy-row-label">EXEMPLES</span>Formation professionnelle · CPF · Apprentissage · CUI · Allègements de charges Fillon</div>
                <div class="policy-row"><span class="policy-row-label">LOGIQUE THÉORIQUE</span>Libérale — il faut lever les obstacles à l'emploi, réduire le coût du travail, rendre le marché plus flexible</div>
                <div class="policy-row"><span class="policy-row-label">EXEMPLE CONCRET</span>1 million de contrats d'apprentissage signés en 2022 et 2023 — record absolu en France</div>
                <div class="policy-row"><span class="policy-row-label">LIMITE</span>Effets lents · Inégalités d'accès · Ne règle pas le problème structurel seul</div>
            </div>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:20px;margin-top:24px;">
            <div>
                <h3 class="article-h3">L'ARE en détail</h3>
                <div class="definition-box"><strong>ALLOCATION D'AIDE AU RETOUR À L'EMPLOI</strong>
                    <p>57 à 75 % du salaire journalier de référence · De 6 à 24 mois max (36 mois pour les +55 ans) · Financée par l'UNEDIC.<br><br>⚠️ 23 % des sorties se font par épuisement des droits. Parmi eux : 31 % retrouvent un emploi dans les 3 mois, 18 % basculent vers le RSA.</p>
                </div>
                <p class="source-note">Source : DG Trésor – Trajectoires après fin de droit (oct. 2025)</p>
            </div>
            <div>
                <h3 class="article-h3">Le CPF</h3>
                <div class="definition-box"><strong>COMPTE PERSONNEL DE FORMATION</strong>
                    <p>Chaque actif accumule des droits à la formation utilisables librement, même en période de chômage. C'est l'outil de reconversion principale pour quelqu'un comme Marc — à condition d'avoir les bons droits accumulés.</p>
                </div>
                <p class="source-note">Source : economie.gouv.fr – Formation professionnelle</p>
            </div>
            <div>
                <h3 class="article-h3">Les allègements de charges</h3>
                <div class="definition-box"><strong>ALLÈGEMENTS FILLON</strong>
                    <p>Réduction des cotisations patronales sur les bas salaires (jusqu'à 6 points au niveau du SMIC). Objectif : rendre l'embauche moins coûteuse pour les emplois peu qualifiés. Estimés à 240 000 emplois créés entre 2016 et 2019.</p>
                </div>
                <p class="source-note">Source : Banque de France – Billet n°368 (oct. 2024)</p>
            </div>
        </div>
    </div>

    <!-- P5 : SALAIRES -->
    <div class="section-divider"><span class="section-num">PARTIE 05</span><span class="section-line"></span><span class="section-name">La Détermination du Salaire</span></div>
    <div class="three-col">
        <div class="col-block">
            <span class="article-tag">Le plancher légal</span>
            <h2 class="article-h2">Le SMIC</h2>
            <div class="inline-stat">
                <div class="val">1 801<span style="font-size:26px;">€</span></div>
                <div class="lbl">BRUT/MOIS EN 2025 (35H)</div>
            </div>
            <p class="article-body" style="font-size:14px;">Le SMIC, c'est le filet de sécurité. En dessous, c'est illégal. Il est revalorisé chaque année selon l'inflation et les salaires. Pour les keynésiens, il soutient le pouvoir d'achat. Pour les libéraux, il peut créer du chômage chez les peu qualifiés dont la productivité ne justifie pas ce niveau.</p>
            <p class="source-note">Source : DG Trésor – Trésor-Éco n°236</p>
        </div>
        <div class="col-block">
            <span class="article-tag">Le dialogue social</span>
            <h2 class="article-h2">Les négociations</h2>
            <p class="article-body" style="font-size:14px;">Les salaires ne tombent pas du ciel. Ils résultent de négociations entre <strong>syndicats</strong> (CGT, CFDT, FO...) et <strong>organisations patronales</strong> (MEDEF, CPME). Ces négociations se font par branche (métallurgie, restauration, commerce...) et fixent des grilles minimales.</p>
            <p class="article-body" style="font-size:14px;">Au niveau de l'entreprise, des accords collectifs peuvent aller au-delà des minima de branche.</p>
        </div>
        <div class="col-block">
            <span class="article-tag">Les autres facteurs</span>
            <h2 class="article-h2">Ce qui fait la différence</h2>
            <div style="display:flex;flex-direction:column;gap:10px;margin-top:8px;">
                <div style="padding:10px;background:var(--cream);border-left:3px solid var(--blue);">
                    <div style="font-size:12px;font-weight:600;color:var(--blue);">Qualification / rareté</div>
                    <div style="font-size:12px;color:#444;margin-top:2px;">Ingénieur data : 55 000 €/an vs caissier : SMIC</div>
                </div>
                <div style="padding:10px;background:var(--cream);border-left:3px solid var(--gold);">
                    <div style="font-size:12px;font-weight:600;color:var(--gold);">Secteur d'activité</div>
                    <div style="font-size:12px;color:#444;margin-top:2px;">Finance, pharma bien payés vs aide à domicile moins</div>
                </div>
                <div style="padding:10px;background:var(--cream);border-left:3px solid var(--red);">
                    <div style="font-size:12px;font-weight:600;color:var(--red);">Taille de l'entreprise</div>
                    <div style="font-size:12px;color:#444;margin-top:2px;">CAC 40 paie en moyenne 30 % de plus que les TPE</div>
                </div>
            </div>
        </div>
    </div>

    <!-- P6 : TYPES -->
    <div class="section-divider"><span class="section-num">PARTIE 06</span><span class="section-line"></span><span class="section-name">Les Trois Types de Chômage</span></div>
    <div class="full-width">
        <span class="article-tag">Décryptage</span>
        <h1 class="article-h1">Frictionnel, conjoncturel, structurel — trois réalités très différentes</h1>
        <p class="article-body" style="max-width:700px;">Il n'y a pas un seul chômage, il y en a plusieurs. Et ce n'est pas anodin : selon le type, le remède n'est pas le même du tout. Confondre les trois, c'est appliquer le mauvais traitement.</p>
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:20px;margin-top:24px;">
            <div class="type-card">
                <div class="type-card-num">TYPE 01</div>
                <div class="type-card-name">Frictionnel</div>
                <div class="type-card-def">Le temps normal entre deux emplois. Même en plein emploi, il y a toujours des gens qui cherchent. C'est le chômage "de transition" — inévitable et finalement pas dramatique.</div>
                <div class="type-card-marc">Marc pendant ses 3 premières semaines : il envoie des CV, attend des réponses, passe des entretiens.</div>
                <div class="type-card-remedy">✓ Remède : meilleure information sur les offres (France Travail, plateformes numériques).</div>
            </div>
            <div class="type-card">
                <div class="type-card-num">TYPE 02</div>
                <div class="type-card-name">Conjoncturel</div>
                <div class="type-card-def">Lié aux cycles économiques. Quand la croissance ralentit ou qu'une crise éclate, les entreprises licencient. La bonne nouvelle : ça disparaît avec la reprise.</div>
                <div class="type-card-marc">La crise de 2008 réduit les commandes de l'usine de Marc → vague de licenciements temporaires dans le secteur.</div>
                <div class="type-card-remedy">✓ Remède keynésien : relance budgétaire, chômage partiel pour éviter les licenciements.</div>
            </div>
            <div class="type-card">
                <div class="type-card-num">TYPE 03</div>
                <div class="type-card-name">Structurel</div>
                <div class="type-card-def">Le plus difficile. Lié à des changements profonds et durables de l'économie : automatisation, mondialisation, disparition de secteurs entiers. Ne disparaît pas avec la reprise.</div>
                <div class="type-card-marc">La chaîne de montage de Marc est remplacée par des robots. Son poste disparaît définitivement — pas temporairement.</div>
                <div class="type-card-remedy">✓ Remède : formation, reconversion professionnelle, CPF, politiques actives de longue durée.</div>
            </div>
        </div>
        <h2 class="article-h2" style="margin-top:32px;">Keynes vs les classiques — deux visions qui s'affrontent</h2>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-top:16px;">
            <div>
                <div style="background:var(--blue);color:white;padding:12px 16px;font-family:'DM Mono',monospace;font-size:11px;letter-spacing:2px;">THÉORIE KEYNÉSIENNE</div>
                <div style="border:1px solid var(--blue);padding:16px;border-top:none;">
                    <p style="font-size:14px;margin-bottom:10px;"><strong>Cause :</strong> Pas assez de demande. Les entreprises n'ont pas assez de commandes — donc elles n'embauchent pas.</p>
                    <p style="font-size:14px;margin-bottom:10px;"><strong>Solution :</strong> Relance budgétaire, investissement public, soutien du pouvoir d'achat.</p>
                    <p style="font-size:14px;"><strong>Exemple :</strong> Chômage partiel Covid-19 — l'État paie les salaires pour éviter les licenciements.</p>
                </div>
            </div>
            <div>
                <div style="background:var(--red);color:white;padding:12px 16px;font-family:'DM Mono',monospace;font-size:11px;letter-spacing:2px;">THÉORIE CLASSIQUE / NÉOCLASSIQUE</div>
                <div style="border:1px solid var(--red);padding:16px;border-top:none;">
                    <p style="font-size:14px;margin-bottom:10px;"><strong>Cause :</strong> Le marché est trop rigide. SMIC trop élevé, licenciements trop encadrés, indemnisations trop généreuses.</p>
                    <p style="font-size:14px;margin-bottom:10px;"><strong>Solution :</strong> Flexibiliser, réduire le coût du travail, réformer l'assurance chômage.</p>
                    <p style="font-size:14px;"><strong>Exemple :</strong> Ordonnances Travail 2017.</p>
                </div>
            </div>
        </div>
        <p class="source-note" style="margin-top:16px;">Source : Citéco – Y a-t-il un remède au chômage ? | Banque de France – Billet n°368 (oct. 2024)</p>
    </div>

    <!-- P7 : DYSFONCTIONNEMENTS -->
    <div class="section-divider"><span class="section-num">PARTIE 07</span><span class="section-line"></span><span class="section-name">Dysfonctionnements du Marché du Travail</span></div>
    <div class="article-grid">
        <div class="article-main">
            <span class="article-tag">Analyse</span>
            <h1 class="article-h1">Pourquoi ça ne s'équilibre pas tout seul ?</h1>
            <p class="article-body dropcap">En théorie économique de base, un marché devrait s'équilibrer spontanément. Offre et demande se rejoignent, tout le monde est content. Mais sur le marché du travail, ça ne fonctionne pas comme ça — et plusieurs mécanismes expliquent pourquoi.</p>
            <div style="display:flex;flex-direction:column;gap:12px;margin:20px 0;">
                <div style="display:flex;gap:16px;padding:14px;border:1px solid var(--light-gray);">
                    <div style="font-family:'Playfair Display',serif;font-size:26px;font-weight:900;color:var(--red);min-width:36px;line-height:1;">1</div>
                    <div><strong>Asymétrie d'information</strong><br><span style="font-size:13px;color:#444;">L'employeur ne sait pas vraiment ce que vaut le candidat avant de l'embaucher. Et le candidat ne sait pas vraiment ce qu'il y a derrière l'offre d'emploi. Cette incertitude crée des frictions — et justifie les CDD comme outil de "test".</span></div>
                </div>
                <div style="display:flex;gap:16px;padding:14px;border:1px solid var(--light-gray);">
                    <div style="font-family:'Playfair Display',serif;font-size:26px;font-weight:900;color:var(--red);min-width:36px;line-height:1;">2</div>
                    <div><strong>Rigidités salariales</strong><br><span style="font-size:13px;color:#444;">Le SMIC et les conventions collectives empêchent les salaires de descendre en dessous d'un certain seuil. Pour les néoclassiques, c'est justement ça qui maintient le chômage — même en période de croissance.</span></div>
                </div>
                <div style="display:flex;gap:16px;padding:14px;border:1px solid var(--light-gray);">
                    <div style="font-family:'Playfair Display',serif;font-size:26px;font-weight:900;color:var(--red);min-width:36px;line-height:1;">3</div>
                    <div><strong>Dualisme du marché</strong><br><span style="font-size:13px;color:#444;">Il y a un marché primaire (CDI, sécurité, salaires corrects) et un marché secondaire (CDD, intérim, précarité). Le problème : passer du second au premier est très difficile. On peut rester coincé dans la précarité longtemps.</span></div>
                </div>
                <div style="display:flex;gap:16px;padding:14px;border:1px solid var(--light-gray);">
                    <div style="font-family:'Playfair Display',serif;font-size:26px;font-weight:900;color:var(--red);min-width:36px;line-height:1;">4</div>
                    <div><strong>Inadéquation (mismatch)</strong><br><span style="font-size:13px;color:#444;">Les compétences disponibles ne correspondent pas aux emplois proposés. En France, des milliers de postes d'infirmières, de plombiers, d'informaticiens restent vacants — pendant que d'anciens ouvriers de l'industrie cherchent en vain.</span></div>
                </div>
                <div style="display:flex;gap:16px;padding:14px;border:1px solid var(--light-gray);">
                    <div style="font-family:'Playfair Display',serif;font-size:26px;font-weight:900;color:var(--red);min-width:36px;line-height:1;">5</div>
                    <div><strong>Le découragement</strong><br><span style="font-size:13px;color:#444;">Après des mois de recherche infructueuse, certains arrêtent de chercher. Ils quittent la population active — et disparaissent des statistiques officielles du chômage. C'est le halo du chômage.</span></div>
                </div>
            </div>
            <p class="source-note">Source : DG Trésor – Segmentation du marché du travail (2013) | Banque de France – De l'emploi au chômage et vice versa (2024)</p>
            <div class="pull-quote">Schumpeter appelait ça la "destruction créatrice" : les nouvelles technologies tuent des emplois pour en créer d'autres. À long terme, c'est positif. À court terme, c'est Marc qui en paie le prix.</div>
            <div class="green-box"><strong>🤖 AUTOMATISATION &amp; IA — OÙ EN EST-ON ?</strong>
                <p style="font-size:13px;line-height:1.7;">Les technologies détruisent en priorité les emplois répétitifs et peu qualifiés · Elles creusent les inégalités de salaires · À long terme, de nouveaux emplois émergent (mais pas les mêmes, pas au même endroit) · L'IA touche désormais aussi les emplois intermédiaires : juristes, comptables, rédacteurs · Le vrai défi : former les gens avant que les nouveaux emplois arrivent.</p>
            </div>
            <p class="source-note">Source : DG Trésor – Trésor-Éco n°341, IA et emploi (avril 2024) | DG Trésor – Destruction créatrice (2020)</p>
        </div>
        <div class="article-sidebar">
            <span class="article-tag">Le modèle à suivre ?</span>
            <h3 class="article-h3">La flexicurité danoise</h3>
            <div class="green-box"><strong>🇩🇰 DANEMARK — FLEXICURITÉ</strong>
                <p style="font-size:13px;line-height:1.65;"><strong>Flexibilité :</strong> Les entreprises peuvent licencier facilement et rapidement.<br><br><strong>Sécurité :</strong> Les chômeurs sont indemnisés jusqu'à 90 % du salaire pendant 2 ans.<br><br><strong>Activation :</strong> Accompagnement intensif obligatoire.<br><br><strong>Résultat :</strong> Chômage autour de 5 % avec forte mobilité professionnelle.<br><br>Le gouverneur de la Banque de France y voit un modèle à adapter pour la France.</p>
            </div>
            <p class="source-note">Source : Banque de France – Leçons d'un banquier central (2024)</p>
            <div style="margin-top:24px;">
                <div class="chart-wrap">
                    <div class="chart-title">Taux de chômage en Europe (2025)</div><canvas id="chartEurope" height="220"></canvas>
                </div>
            </div>
        </div>
    </div>

    <!-- P8 : DÉBAT -->
    <div class="section-divider"><span class="section-num">PARTIE 08</span><span class="section-line"></span><span class="section-name">Le Grand Débat</span></div>
    <div class="full-width">
        <span class="article-tag">Mise en scène</span>
        <h1 class="article-h1">Marc vs le Ministre — « Licencié pour cause de robot »</h1>
        <p class="article-body" style="max-width:700px;">Chaque réplique ci-dessous illustre une notion économique concrète. Le débat part d'une opposition frontale — et finit par une convergence. Parce que la réalité économique, c'est rarement tout blanc ou tout noir.</p>
        <table class="debate-table">
            <thead>
                <tr>
                    <th>🧑‍🏭 Marc — L'ouvrier licencié</th>
                    <th>🏛️ Le Ministre — La réponse officielle</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td id="el-marc1">« Trente ans dans cette usine. Un matin, on m'a dit : la machine fait mieux. J'ai 45 ans. Qui va m'embaucher ? »<br><span class="notion-tag notion-tag-red">→ Chômage structurel · Automatisation</span></td>
                    <td id="el-ministre1">« C'est ce que Schumpeter appelait la destruction créatrice. Internet a supprimé les dactylos et créé les développeurs. L'économie s'adapte. »<br><span class="notion-tag notion-tag-blue">→ Destruction créatrice · Vision libérale</span></td>
                </tr>
                <tr>
                    <td id="el-marc2">« Et pendant que j'attends ces nouveaux emplois, je vis avec quoi ? Mon ARE dure 24 mois. Et après, c'est le RSA ? »<br><span class="notion-tag notion-tag-red">→ Politiques passives · Halo du chômage</span></td>
                    <td id="el-ministre2">« C'est pour ça qu'on a le CPF, France Travail, les formations certifiantes. Les outils existent — il faut les utiliser. »<br><span class="notion-tag notion-tag-blue">→ Politiques actives · CPF · France Travail</span></td>
                </tr>
                <tr>
                    <td>« Mes droits CPF ne couvrent pas la formation qui m'intéresse. Et les formations disponibles dans ma région ne correspondent pas aux offres. »<br><span class="notion-tag notion-tag-red">→ Mismatch · Spécificités géographiques</span></td>
                    <td>« C'est le problème du mismatch. On finance des formations certifiantes et on augmente les contrats en alternance — 1 million signés en 2023. »<br><span class="notion-tag notion-tag-blue">→ Inadéquation compétences / emplois</span></td>
                </tr>
                <tr>
                    <td>« Au Danemark, un ouvrier licencié est indemnisé à 90 % ET reconverti en 6 mois. Ici on subit sans vrai filet. »<br><span class="notion-tag notion-tag-red">→ Comparaison internationale · Rigidités</span></td>
                    <td>« La flexicurité scandinave, c'est notre modèle. Les réformes récentes vont dans ce sens : plus d'accompagnement, plus de flexibilité, plus de sécurité pour les transitions. »<br><span class="notion-tag notion-tag-blue">→ Flexicurité · Politiques actives comparées</span></td>
                </tr>
            </tbody>
        </table>
        <div class="green-box" style="margin-top:24px;"><strong>🤝 LA CONVERGENCE — CE SUR QUOI ILS S'ACCORDENT À LA FIN</strong>
            <p style="font-size:14px;line-height:1.75;">1. Le chômage structurel lié à l'automatisation est réel et ne disparaîtra pas seul. Il faut une politique active de reconversion à grande échelle.<br>2. La formation professionnelle est la clé — mais elle doit être accessible à tous, y compris les seniors et les peu qualifiés.<br>3. L'objectif à long terme : un modèle de flexicurité à la française — protection sociale forte ET vraie flexibilité du marché.</p>
        </div>
    </div>

    <!-- SYNTHÈSE -->
    <div class="section-divider"><span class="section-num">SYNTHÈSE</span><span class="section-line"></span><span class="section-name">Tableau de Bord Final</span></div>
    <div class="full-width">
        <h2 class="article-h2">Quel remède pour quel type de chômage ?</h2>
        <div class="chart-wrap" style="margin-top:16px;">
            <div class="chart-title">Répartition politique passive / active selon le type de chômage</div><canvas id="chartSynthese" height="120"></canvas>
        </div>
    </div>

    <!-- BIBLIOGRAPHIE -->
    <div class="biblio">
        <div class="biblio-title">📚 Bibliographie &amp; Sources</div>
        <div class="biblio-cols">
            <div>
                <div class="biblio-item">INSEE – Essentiel sur le chômage 2025 · insee.fr/fr/statistiques/4805248</div>
                <div class="biblio-item">INSEE – Informations rapides n°34 (T4 2025) · insee.fr/fr/statistiques/8735266</div>
                <div class="biblio-item">Banque de France – Billet n°368 (oct. 2024) · banque-france.fr</div>
                <div class="biblio-item">Banque de France – Leçons d'un banquier central (2024)</div>
                <div class="biblio-item">Citéco – Le marché du travail · citeco.fr/le-marche-du-travail</div>
                <div class="biblio-item">Citéco – Le chômage (dossier 28 ressources) · citeco.fr/le--chomage</div>
                <div class="biblio-item">Citéco – Dossier chômage PDF · citeco.fr/IMG/pdf/dossier_chomage_1_.pdf</div>
                <div class="biblio-item">economie.gouv.fr – Dico de l'éco · economie.gouv.fr/facileco</div>
                <div class="biblio-item">economie.gouv.fr – Pôle emploi → France Travail (2024)</div>
                <div class="biblio-item">economie.gouv.fr – Formation professionnelle</div>
                <div class="biblio-item">economie.gouv.fr – Aides à l'embauche et CUI</div>
            </div>
            <div>
                <div class="biblio-item">DG Trésor – Trésor-Éco n°341 : IA et emploi (avril 2024)</div>
                <div class="biblio-item">DG Trésor – Évaluation réformes assurance chômage (2015)</div>
                <div class="biblio-item">DG Trésor – Trajectoires après fin de droit (oct. 2025)</div>
                <div class="biblio-item">DG Trésor – Destruction créatrice et productivité (2020)</div>
                <div class="biblio-item">DG Trésor – Segmentation du marché du travail (2013)</div>
                <div class="biblio-item">DG Trésor – Trésor-Éco n°188 : Indemnisation du chômage (2016)</div>
                <div class="biblio-item">DG Trésor – Trésor-Éco n°236 : Salaires minimaux (2019)</div>

            </div>
        </div>
    </div>
    <div class="footer" id="el-footer">L'ÉCONOMISTE · NUMÉRO SPÉCIAL JUIN 2026 · ÉCONOMIE GÉNÉRALE CHAPITRE 8 · MARTIN &amp; FLORIAN</div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
    <script>
        Chart.defaults.font.family = "'DM Mono', monospace";
        Chart.defaults.color = "#555";

        function makeCharts() {
            new Chart(document.getElementById('chartSecteur'), {
                type: 'doughnut',
                data: {
                    labels: ['Tertiaire (services)', 'Secondaire (industrie & BTP)', 'Primaire (agriculture, pêche, mines, etc)'],
                    datasets: [{
                        data: [77, 20, 3],
                        backgroundColor: ['#1A3A6B', '#B8860B', '#C8251A'],
                        borderWidth: 3,
                        borderColor: '#F7F3EC'
                    }]
                },
                options: {
                    responsive: true,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                font: {
                                    size: 11
                                },
                                padding: 16
                            }
                        }
                    },
                    cutout: '60%'
                }
            });
            new Chart(document.getElementById('chartEvo'), {
                type: 'line',
                data: {
                    labels: ['1975', '1980', '1985', '1990', '1995', '2000', '2005', '2008', '2010', '2012', '2015', '2017', '2019', '2021', '2023', '2026'],
                    datasets: [{
                        label: 'Taux de chômage (%)',
                        data: [4, 6.3, 10.1, 9, 11.5, 9, 9.3, 7.4, 9.5, 10.2, 10.5, 9.4, 8.5, 8, 7.3, 8.1],
                        borderColor: '#C8251A',
                        backgroundColor: 'rgba(200,37,26,0.08)',
                        borderWidth: 2.5,
                        pointBackgroundColor: '#C8251A',
                        pointRadius: 3,
                        fill: true,
                        tension: 0.3
                    }]
                },
                options: {
                    responsive: true,
                    plugins: {
                        legend: {
                            display: false
                        }
                    },
                    scales: {
                        y: {
                            min: 2,
                            max: 13,
                            grid: {
                                color: 'rgba(0,0,0,0.06)'
                            },
                            ticks: {
                                callback: v => v + '%',
                                font: {
                                    size: 10
                                }
                            }
                        },
                        x: {
                            grid: {
                                display: false
                            },
                            ticks: {
                                font: {
                                    size: 10
                                }
                            }
                        }
                    }
                }
            });
            new Chart(document.getElementById('chartGroupes'), {
                type: 'bar',
                data: {
                    labels: ['15–24 ans', 'Sans diplôme', 'Moyenne FR', 'Hommes', 'Femmes', '25–49 ans', '50 ans et +'],
                    datasets: [{
                        label: 'Taux de chômage (%)',
                        data: [19.8, 18, 8.1, 7.8, 7.6, 6.9, 5.0],
                        backgroundColor: ['#C8251A', '#C8251A', '#B8860B', '#B8860B', '#B8860B', '#1A3A6B', '#1A3A6B'],
                        borderRadius: 0,
                        borderWidth: 0
                    }]
                },
                options: {
                    responsive: true,
                    indexAxis: 'y',
                    plugins: {
                        legend: {
                            display: false
                        }
                    },
                    scales: {
                        x: {
                            grid: {
                                color: 'rgba(0,0,0,0.06)'
                            },
                            ticks: {
                                callback: v => v + '%',
                                font: {
                                    size: 10
                                }
                            }
                        },
                        y: {
                            grid: {
                                display: false
                            },
                            ticks: {
                                font: {
                                    size: 10
                                }
                            }
                        }
                    }
                }
            });
            new Chart(document.getElementById('chartEurope'), {
                type: 'bar',
                data: {
                    labels: ['Espagne', 'France', 'Italie', 'UE-27', 'Belgique', 'Allemagne', 'Pays-Bas', 'Danemark'],
                    datasets: [{
                        data: [11.5, 8.1, 6.7, 6.0, 5.7, 3.4, 3.7, 5.1],
                        backgroundColor: ['#C8251A', '#B8860B', '#B8860B', '#1A3A6B', '#1A3A6B', '#1A7A4A', '#1A7A4A', '#1A7A4A'],
                        borderWidth: 0
                    }]
                },
                options: {
                    responsive: true,
                    plugins: {
                        legend: {
                            display: false
                        }
                    },
                    scales: {
                        y: {
                            grid: {
                                color: 'rgba(0,0,0,0.06)'
                            },
                            ticks: {
                                callback: v => v + '%',
                                font: {
                                    size: 10
                                }
                            }
                        },
                        x: {
                            grid: {
                                display: false
                            },
                            ticks: {
                                font: {
                                    size: 9
                                }
                            }
                        }
                    }
                }
            });
            new Chart(document.getElementById('chartSynthese'), {
                type: 'bar',
                data: {
                    labels: ['Frictionnel', 'Conjoncturel', 'Structurel', 'Coût du travail', 'Découragement'],
                    datasets: [{
                        label: 'Politique passive',
                        data: [20, 80, 20, 10, 40],
                        backgroundColor: '#1A3A6B',
                        stack: 'stack'
                    }, {
                        label: 'Politique active',
                        data: [80, 20, 80, 90, 60],
                        backgroundColor: '#C8251A',
                        stack: 'stack'
                    }]
                },
                options: {
                    responsive: true,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                font: {
                                    size: 11
                                },
                                padding: 16
                            }
                        }
                    },
                    scales: {
                        x: {
                            stacked: true,
                            grid: {
                                display: false
                            }
                        },
                        y: {
                            stacked: true,
                            max: 100,
                            ticks: {
                                callback: v => v + '%',
                                font: {
                                    size: 10
                                }
                            },
                            grid: {
                                color: 'rgba(0,0,0,0.06)'
                            }
                        }
                    }
                }
            });
        }
        makeCharts();
    </script>
</body>

</html>
