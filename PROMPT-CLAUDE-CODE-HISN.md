# Prompt Claude Code — intégrer les maquettes HISN

Je veux que tu mettes à jour l’interface de l’application principale HISN en t’appuyant réellement sur les maquettes publiées ici :

https://github.com/ademhadj32/hisn-maquettes

Le dépôt principal à examiner est :

https://github.com/gueltamohamed17/HISN

## Maquettes à consulter en premier

- `hisn-dynamic-site.html` : référence visuelle principale du site vitrine, surtout son grand héros bleu.
- `hisn-dashboard.html` : référence de l’application et du tableau de bord.
- `hisn-assistant-soc.html` : référence de l’espace Assistant SOC.
- `hisn-mark.png` : logo HISN.

Lis aussi le `README.md` des maquettes. Ouvre vraiment les fichiers HTML pour examiner la composition, les couleurs, les espacements, le contenu et les animations. Puis explore la page actuelle correspondante dans l’application HISN avant de modifier son code.

## Priorité 1 — corriger la page d’accueil

La page d’accueil actuelle ne ressemble pas encore assez à `hisn-dynamic-site.html`. Le héros est le problème le plus visible. Reproduis son aspect et sa composition de près, sans remplacer le contenu par une version simplifiée ou réarrangée.

Dans le grand héros bleu nuit, garde cette hiérarchie et ces textes :

- Titre : « Gardez une longueur d’avance. »
- Texte : « HISN rassemble vos alertes, vos investigations et vos réponses dans un espace clair, assisté par l’intelligence et pensé pour les équipes de sécurité. »
- Boutons « Découvrir HISN » et « Voir comment ça marche ».
- À droite, le panneau de démonstration « HISN / SECURITY OPERATIONS » avec l’état « SYSTÈME ACTIF », les statistiques « MENACES ANALYSÉES · 24 H / 1 284 » et « INCIDENTS ACTIFS / 18 », leurs mini-graphiques SVG et le « FIL DE SÉCURITÉ · EN DIRECT » avec les trois événements de la maquette.

Rétablis un fond bleu nuit couvrant tout le héros, les textes blancs et bleu clair, le panneau sombre à droite et l’équilibre gauche/droite montré dans la maquette. Fais en sorte que la zone bleue ne se réduise pas à une petite bande ou ne disparaisse pas : vérifie sa hauteur, sa largeur, son débordement et son comportement aux tailles d’écran courantes. Garde le logo et le bandeau des technologies qui défilent sous le héros. Le halo cyan doit suivre le pointeur dans le héros comme dans la maquette, avec une grille discrète et des animations douces. Ajoute aussi une profondeur parallax légère entre le décor, les textes et le panneau lors du défilement, ainsi que des apparitions progressives liées au scroll dans les sections suivantes. Compare le résultat à `hisn-dynamic-site.html` et corrige les écarts visuels les plus évidents avant de terminer.

## Priorité 2 — Assistant SOC

Reprends `hisn-assistant-soc.html` pour l’espace Assistant SOC :

- Accueil personnalisé avec une salutation déterminée par l’heure locale et le nom du profil connecté (« Bonjour », « Bon après-midi » ou « Bonsoir »). Ne laisse pas un « Bonjour » fixe s’afficher le soir ou la nuit.
- Fond bleu nuit étoilé, lueur cyan interactive liée au pointeur et mouvements fluides.
- Panneau d’historique avec recherche et conversations précédentes réellement disponibles dans l’application.
- Les quatre suggestions : incidents à examiner, score de posture, vulnérabilités et défense contre la force brute (T1110).
- Champ de question clairement visible.
- Texte de confidentialité : IP internes, hôtes, utilisateurs et secrets sont masqués avant tout envoi; l’assistant ne peut lancer aucune action.
- Si aucun LLM cloud n’est configuré, garde le message correspondant et le lien vers les Paramètres.

Relie l’historique aux conversations réellement prises en charge par l’application. N’affiche pas les exemples de la maquette comme de vraies conversations utilisateur. Si le dépôt ne stocke pas l’historique, respecte le comportement réellement prévu et signale clairement cette limite au lieu de simuler une persistance.

## Priorité 3 — accueil animé après connexion

Garde le formulaire de connexion et son fonctionnement actuels. Après une authentification réellement réussie, affiche brièvement un grand message d’accueil animé avec le nom du profil connecté, puis ouvre automatiquement le dashboard normal. Le texte doit suivre l’heure locale : « Bonjour, [nom] » le matin et dans la journée, « Bonsoir, [nom] » le soir et la nuit. Tu peux utiliser « Bon après-midi, [nom] » si cela s’intègre naturellement au produit. Utilise le fuseau horaire déjà défini par l’application; s’il n’y en a pas, celui du navigateur. Si le nom du profil n’est pas disponible, affiche une formule de bienvenue sans inventer de nom.

Cette animation doit apparaître uniquement après une connexion réussie. Ne change pas le parcours d’authentification, ne contourne pas les contrôles d’accès, ne montre pas l’accueil en cas d’échec, et ne bloque pas l’arrivée au dashboard. Garde une transition courte, fluide, responsive et compatible avec `prefers-reduced-motion`. Sur le dashboard, la salutation doit elle aussi se mettre à jour selon l’heure, au lieu de rester « Bonjour » toute la journée.

## Direction visuelle et mouvement

Garde le langage graphique HISN : bleu nuit, cyan, surfaces claires dans le tableau de bord, typographie et icônes cohérentes, espacements maîtrisés. Réutilise les composants et styles déjà présents quand ils correspondent aux maquettes. Ajoute les animations sans sacrifier la lisibilité, la navigation au clavier ou les performances. Respecte `prefers-reduced-motion` et adapte les écrans au mobile, à la tablette et au bureau.

## Effets immersifs pour l’accueil et le dashboard

Inspire-toi des expériences interactives de Lusion : https://lusion.co/ . Applique ces effets uniquement à la page d’accueil et au dashboard, sans changer les autres écrans :

- Accueil : fond bleu interactif qui suit doucement la souris, plusieurs couches de parallaxe à des vitesses différentes au scroll, animations de révélation et transitions de fond entre les sections pour créer un scrollytelling fluide.
- Dashboard : halo discret piloté par le pointeur dans le panneau Copilote HISN, profondeur légère sur les cartes et graphiques, apparitions au scroll et transitions fluides entre les états visuels.
- Garde les textes, graphiques et commandes très lisibles. Les effets ne doivent jamais gêner la sélection, le clic, le clavier ou les interactions de sécurité.
- Privilégie CSS, SVG ou Canvas si cela suffit. N’ajoute Three.js, WebGL ou des shaders que si la stack du projet les utilise déjà ou si un effet précis le justifie; vérifie le coût et prévois une version de repli.
- Réduis ou désactive les mouvements selon `prefers-reduced-motion`, sur les appareils moins puissants et sur mobile lorsque le pointeur n’est pas disponible.

## Fonctionnalités et sécurité

Explore les routes, menus, formulaires, API et fonctions déjà implémentés. Relie les actions de l’interface aux fonctions réelles du projet. Préserve l’authentification, les sessions, les rôles et permissions RBAC, les protections CSRF, les journaux d’audit et le masquage des secrets. N’invente ni intégration, ni données de production, ni fonctionnement backend. N’affiche jamais une réponse factice comme si elle venait d’un LLM connecté.

## Méthode et limites

1. Inspecte le dépôt principal, identifie la stack et retrouve les pages d’accueil, connexion, dashboard et Assistant SOC.
2. Examine les maquettes publiées et relève les différences entre l’interface actuelle et les références.
3. Corrige en priorité la page d’accueil pour retrouver le héros bleu et sa composition de référence.
4. Aligne l’Assistant SOC sur sa maquette en respectant les possibilités réellement disponibles dans le projet.
5. Ajoute l’accueil personnalisé temporisé après une authentification réussie et vérifie qu’il mène au dashboard normal.
6. Garde les comportements existants et n’efface aucune fonction sans expliquer pourquoi.
7. Résume les fichiers modifiés, ce qui est réellement connecté au backend et les limites rencontrées.
8. Ne commit, ne pousse ni ne déploie les changements sans mon accord.

