---
title: "À propos"
summary: "Mon domaine de veille, mon ikigai, mes taxonomies et le choix de Hugo"
ShowToc: true
ShowReadingTime: false
---

Je m'appelle **Steve Benjamin**, étudiant en 3e année du Bachelor en Ingénierie des médias (COMEM) à la HEIG-VD. Ce blog est le livrable du laboratoire de veille technologique de Marc Friederich.

## Mon domaine de veille

**Actifs numériques et investissement grand public.**

Je suis deux mouvements qui se rejoignent : la **crypto, la blockchain et la tokenisation** qui entrent dans la finance traditionnelle (banques, gestion de fortune), et tout ce qui rend **l'investissement simple, sûr et ludique** : l'expérience utilisateur, la gamification et l'intelligence artificielle. Mon industrie : la fintech, la banque et la gestion de fortune, surtout en Suisse.

Mes cinq sous-domaines :

1. **Crypto en banque** : tokenisation, stablecoins, conservation des actifs, ETF crypto.
2. **Régulation** : FINMA, loi sur les établissements financiers, MiCA en Europe, protection des investisseurs.
3. **UX et gamification** : onboarding, confiance, gamification éthique (parcours, histoire, personnage, quiz).
4. **IA et investissement** : coachs IA, robo-advisors, résumés d'actualités.
5. **Éducation financière** : intérêts composés, investissement régulier, diversification.

## Ce qui me lie à ce domaine : mon ikigai

![Mon ikigai : ce que j'aime, ce en quoi je suis doué, ce dont le monde a besoin et ce pour quoi on peut me payer](ikigai.svg)

| Cercle | Pour moi |
| :--- | :--- |
| Ce que j'aime | La finance et la crypto, coder des bots de trading, le design, la gamification |
| Ce en quoi je suis doué | Créer des sites et des applications, l'IA et les prompts, l'analyse technique (RSI, MACD, SMA), expliquer l'investissement |
| Ce dont le monde a besoin | Vaincre la peur d'investir, savoir par où commencer, commencer tôt grâce aux intérêts composés |
| Ce pour quoi on peut me payer | Chef de projet fintech, expert crypto et blockchain pour une banque, gamification en gestion de fortune |

**Mon ikigai :** créer des outils d'investissement simples, sûrs et ludiques, avec un coach IA, pour que les 18-40 ans osent investir tôt. Mes valeurs : la confiance, la sécurité et la simplicité. Ma limite : pas de trading qui ressemble à un jeu d'argent.

Tout est parti d'un projet personnel, Crypto Trade Hub, où j'ai codé des bots qui analysent le marché crypto. J'ai aussi un certificat en finance décentralisée (DeFi). Autour de moi, beaucoup de gens de mon âge n'investissent pas : ils ont peur, trouvent ça trop compliqué et ne savent pas par où commencer. Cette veille me prépare à mon futur métier : chef de projet dans une fintech, puis expert crypto dans une banque.

## Comment j'organise ma veille : les taxonomies

Chaque article reçoit **une seule catégorie** et **plusieurs tags**. Ces taxonomies sont les mêmes que dans mes notes de veille ; elles servent à retrouver un signal et à relier des signaux entre eux.

- **Les catégories** sont exclusives. Les articles d'analyse de signaux sont rangés dans l'un de mes cinq sous-domaines ; les articles sur ma façon de travailler (mon système de veille, l'apprentissage avec l'IA) sont dans la catégorie « Méthode ». Les catégories montrent d'un coup d'œil les sujets que je couvre bien et ceux que je néglige.
- **Les tags** sont ouverts : ils relient des articles de catégories différentes. Ils décrivent l'acteur (banque, fintech, régulateur), le pays (Suisse, UE, États-Unis), l'entreprise (UBS, SoFi…), la technologie (blockchain, IA, stablecoin), l'horizon (maintenant ou plus tard) et le format (article, étude, podcast).

Par exemple, l'article sur UBS est dans la catégorie « Crypto en banque », avec les tags UBS, Suisse et tokenisation. Le tag « suisse » permet ensuite de retrouver tous les signaux suisses, quelle que soit leur catégorie, et le tag « plus tard » rassemble les signaux dont l'utilité viendra dans quelques années. Sur les pages Catégories et Tags, on peut choisir plusieurs catégories ou tags pour filtrer les articles.

## Comment j'ai fait ce site : le choix de Hugo

Ce site est généré avec **Hugo**, un générateur de site statique (SSG) écrit en Go. Hugo transforme mes articles en Markdown en simples fichiers HTML, CSS et JavaScript. **GitHub Actions** génère le site à chaque modification, et **GitHub Pages** l'héberge gratuitement.

**Frugalité :** un site statique n'a besoin ni de base de données, ni de serveur applicatif. Il consomme peu de ressources, se charge vite et offre peu de failles de sécurité. J'ai choisi le thème **PaperMod** pour la même raison, après l'avoir comparé à Blowfish et Congo avec les critères du cours (communauté, dépendances, design, quantité de code, dernières mises à jour) : il n'a aucune dépendance JavaScript à compiler (ni Node.js, ni webpack), il est très suivi et encore maintenu, et son design sobre met le texte en avant, ce qui convient à un sujet comme la finance, où la clarté inspire confiance.

**Longévité :** mes articles sont de simples fichiers Markdown, lisibles sans aucun outil, et le site généré est du HTML que n'importe quel navigateur pourra afficher dans vingt ans. Tout est versionné avec Git.

**La dette technique que j'accepte :** j'ai fixé la version de Hugo dans la chaîne de publication, et j'ai copié le thème PaperMod directement dans mon dépôt, plutôt que de le lier comme sous-module Git. Le site ne change donc jamais sans moi, et toutes mes modifications du design (barre de navigation, cartes, filtres par catégories et tags) sont dans mes propres fichiers, sans toucher au thème. En contrepartie, le thème ne reçoit plus de mises à jour automatiques : si une future version de Hugo n'est plus compatible, je devrai le mettre à jour moi-même. C'est une dette assumée, que je documente ici pour la gérer en connaissance de cause.
