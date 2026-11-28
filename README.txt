ATHÉHA QR — Version 1 (prototype local)

CONTENU
- Ajout, recherche, modification et suppression de clients
- Enregistrement local des consommations, crédits, paiements et avances
- Horodatage automatique (date et heure)
- Historique par client
- Tableau de bord
- Code PIN administrateur simple
- Exportation et importation d'une sauvegarde JSON
- Base locale du navigateur et mise en cache de l'application

LIMITES IMPORTANTES
- Cette version est un prototype local, pas encore une application publiée.
- Les données restent sur le navigateur de cet appareil.
- La synchronisation cloud, les comptes employés séparés et l'espace web des clients ne sont pas encore activés.
- Le QR code utilise une bibliothèque chargée depuis Internet lors de son affichage. Le scanner QR et le stockage photo avancé seront ajoutés/renforcés dans les prochaines étapes.
- Le PIN de ce prototype n'est pas une sécurité suffisante pour des données commerciales sensibles. Ne l'utilisez pas encore comme système de production.
- Ne saisissez pas de vraies données sensibles avant mise en place de la sécurité et des sauvegardes testées.

INSTALLATION
Pour que le mode hors connexion et l'installation comme application fonctionnent, le site doit être servi en HTTPS (par exemple GitHub Pages).
Ouvrir l'adresse HTTPS sur Chrome Android, puis menu ⋮ > Ajouter à l'écran d'accueil / Installer.
Ne pas ouvrir index.html directement depuis le dossier Téléchargements : le service worker ne fonctionnera pas en file://.

PROCHAINE ÉTAPE
Publier ce dossier sur un dépôt GitHub puis activer GitHub Pages. Ensuite tester sur le téléphone avant d'ajouter le serveur sécurisé et l'espace client.
