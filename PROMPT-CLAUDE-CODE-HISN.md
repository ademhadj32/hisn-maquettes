# Prompt pour Claude Code — HISN

Je veux intégrer le design de mes maquettes HISN dans l’application principale du dépôt.

## Références jointes

- `hisn-dashboard.html` : référence principale pour le logiciel et son tableau de bord.
- `hisn-assistant-soc.html` : référence dédiée à l’espace Assistant SOC, avec accueil personnalisé, historique, suggestions et animations.
- `hisn-login.html` : référence dédiée à la page de connexion, son ambiance animée, ses champs et ses retours d’interface.
- `hisn-dynamic-site.html` : référence pour le site vitrine et son héros animé.
- `hisn-mark.png` : logo à utiliser.

Commence par ouvrir ces fichiers et explorer le code du dépôt. Comprends les routes, composants, API et fonctions déjà présentes. Ensuite, applique le design des maquettes à l’application existante.

## Direction visuelle

Reprends en priorité le dashboard : sidebar, topbar, palette bleu nuit et cyan, cartes, tableaux, indicateurs, graphiques, boutons et espacements. Pour l’Assistant SOC, utilise `hisn-assistant-soc.html` comme référence d’interface : accueil « Bonjour, [nom] », historique des conversations, recherche, suggestions de questions, fond étoilé interactif et transitions fluides. Pour la connexion, utilise `hisn-login.html` comme référence visuelle : ambiance bleu nuit, halo interactif, animations légères, formulaire accessible et responsive. Lie l’authentification et la récupération de mot de passe aux routes réellement présentes; ne conserve pas les actions de démonstration dans le produit. Garde l’avertissement sur l’absence de LLM cloud configuré et la note de confidentialité. N’affiche pas les réponses de démonstration comme des réponses issues du backend. Utilise la maquette du site pour le héros, les sections vitrines et le mouvement des éléments. Garde le logo HISN.

## Animations à intégrer

- Dans le grand héros bleu du site, ajoute un halo bleu visible mais doux qui suit le pointeur.
- Donne un léger effet de profondeur à l’aperçu du tableau de bord au mouvement de la souris.
- Fais réagir le panneau Copilote HISN du dashboard au pointeur avec une lumière bleue.
- Anime doucement l’apparition des cartes et les chiffres des indicateurs.
- Ajoute des retours visuels cohérents au survol et au clic sur boutons, filtres, menus et cartes.
- Fais défiler en continu les logos ou technologies réellement présents dans le produit; suspends le défilement au survol.
- Respecte `prefers-reduced-motion`, le responsive et les performances.

## Fonctionnalités HISN à représenter

Le descriptif fourni présente HISN comme une plateforme d’administration qui couvre la configuration initiale, la connexion et les sessions, la gestion des utilisateurs, les rôles et permissions RBAC, les connecteurs, les paramètres et les journaux d’audit en lecture seule. Un flux `/ws/audit` est mentionné, à utiliser seulement si son implémentation est confirmée dans le dépôt.

Explore les pages et menus disponibles. Rends les boutons, filtres, formulaires et actions fonctionnels en les reliant aux API et fonctions réelles du projet. Préserve l’authentification, les permissions serveur, les protections CSRF, les sessions et le masquage des secrets.

N’invente pas d’intégrations, de données de production ou de fonctions backend. Si une fonction visible dans les maquettes n’existe pas dans le projet, indique-le et montre clairement qu’elle est indisponible ou en cours de développement. N’utilise des données fictives que dans un environnement de démonstration isolé.

## Méthode et limites

1. Inspecte le dépôt et identifie la stack, les routes, composants, API et tests déjà présents.
2. Applique le thème dans l’application principale, sans créer une application parallèle.
3. Garde les comportements et intégrations existants; ne supprime pas de fonction sans explication.
4. Vérifie les affichages mobile, tablette et ordinateur ainsi que les interactions importantes.
5. Lance seulement les vérifications déjà prévues par le dépôt et rapporte leur résultat réel.
6. Ne modifie aucune donnée réelle et ne réalise aucune action destructive.
7. Ne commit, ne pousse et ne déploie rien sans mon accord.
8. Termine par un résumé des fichiers modifiés, des fonctions reliées au backend, des limites constatées et des vérifications réalisées.

