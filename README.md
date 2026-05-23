
Je souhaite que vous génériez le code source d’une application Android (projet complet) inspirée de Kotatsu ou de son fork Kotatsu-Redo. L’application doit être fonctionnelle, avec la même interface utilisateur moderne, les mêmes fonctionnalités principales (lecture de manga, téléchargement, gestion de bibliothèque, synchronisation, etc.), mais personnalisée selon les exigences ci-dessous.

1. Nom de l’application et identité visuelle

· Nom de l’application : Yomi (lecture en japonais).
    Sous-titre (affiché sur l’écran de démarrage et dans “À propos”) : Manga Flow par Okitakoy Corp.
· Logo : créez un logo moderne, minimaliste, représentant un œil stylisé avec une pupille en forme de page de manga ou un origami de papier. Couleurs : dégradé de violet profond à cyan électrique. Le logo doit être fourni en XML drawable (vectoriel) pour Android.
· Thème principal : Material You (dynamique) avec possibilité pour l’utilisateur de choisir manuellement entre trois thèmes fixes :
  · Clair (fond blanc, texte noir)
  · Sombre (fond noir, texte blanc)
  · Ambre / Sépia (fond beige clair, texte brun foncé) – idéal pour la lecture nocturne.
    Le thème par défaut suit le thème système.

2. Ajout d’une section FAQ propre à votre entreprise

Dans le menu latéral (drawer) ou dans les paramètres, ajoutez une option nommée « Okitakoy Corp » ou « À propos / FAQ ». Cette page doit contenir un texte formaté (HTML ou Markdown) :

Qui sommes-nous ?
Cette application est éditée et maintenue par Okitakoy Corp, une entreprise innovante créée par Précieux Okitakoy.
Okitakoy Corp s’engage à offrir la meilleure expérience de lecture de manga, en respectant la culture otaku et en facilitant l’accès aux œuvres via des sources ouvertes.

FAQ :

· Comment ajouter des sources ?
  Rendez-vous dans Paramètres > Sources, vous pouvez activer/désactiver les sources intégrées ou en ajouter manuellement via une URL JSON.
· Mes données sont-elles synchronisées entre appareils ?
  Oui, grâce à notre serveur de synchronisation optionnel (auto-hébergé ou public). Activez la synchronisation dans les paramètres.
· L’application est-elle gratuite ?
  Oui, Yomi est totalement gratuite, sans publicité, et le restera toujours.
· Puis-je contribuer au projet ?
  Bien sûr ! Le code est open source (licence GPL v3). Consultez notre dépôt GitHub.

Assurez-vous que le texte mentionne explicitement « créée par Précieux Okitakoy » et « Okitakoy Corp ».

3. Personnalisations techniques

· Remplacez toutes les occurrences publiques du nom “Kotatsu” dans l’interface (titres, messages, toast, notifications) par Yomi.
· Conservez l’architecture modulaire : parsing, téléchargement, bibliothèque locale, lecteur.
· Ajoutez un écran de chargement (splash screen) avec le nouveau logo, le nom Yomi et le sous-titre Manga Flow par Okitakoy Corp.
· Dans le fichier strings.xml et les fichiers de configuration (build.gradle), mettez applicationId comme com.yomi.mangaflow.
· Le dépôt GitHub généré doit contenir un README expliquant qu’il s’agit d’un fork personnalisé de Kotatsu-Redo, avec les crédits appropriés (licence GPL/v3) et un lien vers le projet original. Ajoutez une section “À propos” mentionnant Okitakoy Corp comme entité responsable de ce fork.

4. Instructions de génération pour l’IA

· Vous devez produire l’intégralité du code nécessaire (ou une structure de projet complète avec les fichiers modifiés) pour que je puisse compiler l’application sous Android Studio.
· Si vous ne pouvez pas générer tous les fichiers en une seule réponse, générez au moins :
  · La structure de dossiers (arborescence).
  · Les modifications des fichiers principaux : MainActivity.kt, SettingsFragment.kt (ou l’équivalent pour les thèmes), NavigationDrawer.kt, et le fragment de la FAQ.
  · Le code du logo en XML drawable (vectoriel).
  · Un script ou des instructions pour remplacer automatiquement toutes les chaînes “Kotatsu” par “Yomi” dans les ressources et les fichiers Kotlin/Java.
  · La logique de changement de thème (clair, sombre, sépia) avec sauvegarde du choix utilisateur.
· L’interface doit être identique à celle de Kotatsu-Redo (version récente) : lecteur double-pages, mode webtoon, téléchargement offline, gestion de bibliothèque avec favoris, historique, etc.
· Assurez la compatibilité Android 13+ (API 33+) et une bonne performance.

5. Contraintes de qualité

· Code propre, commenté (français ou anglais).
· Application légère, rapide, sans publicité intrusive.
· La FAQ doit être accessible depuis le menu latéral ou les paramètres.

6. Objectif final

Obtenir un projet Android prêt à être compilé, nommé Yomi, avec un logo original, un sélecteur de thème (clair/sombre/sépia), et une section FAQ glorifiant Okitakoy Corp et Précieux Okitakoy comme créateurs.
