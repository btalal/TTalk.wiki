<html>
<body>
<!--StartFragment--><h1><span>TTalk — Guide d’utilisation</span></h1><p><strong><span>TTalk est une messagerie simple, chiffrée de bout en bout, pour Windows et Android.</span></strong></p><p><span>Elle permet d’échanger des messages et des fichiers, de créer des groupes et de retrouver ses contacts et son historique après un redémarrage.</span></p><h2><span>Versions disponibles</span></h2><div><div><div>
Plateforme | Statut | Téléchargement
-- | -- | --
Windows 10/11 x64 | Version stable 0.5.0 | Télécharger le ZIP Windows
Android 7.0 et versions ultérieures | Version stable 0.5.0 | Télécharger l’APK Android signé
iPhone sous iOS 15 et versions ultérieures | Préversion, à valider sur appareil réel | Consulter le guide mobile

</div></div></div><p><span>Sur un réseau d’établissement, les connexions HTTPS/WebSocket peuvent être filtrées. Contactez l’administrateur réseau si nécessaire.</span></p><h2><span>Signaler un problème</span></h2><p><span>Ouvrez un ticket dans les </span><a href="https://github.com/btalal/TTalk/issues"><span><span><span>Issues du projet</span></span></span></a><span> en précisant :</span></p><ul><li><span>la version de TTalk ;</span></li><li><span>votre version de Windows ou d’Android ;</span></li><li><span>les étapes permettant de reproduire le problème ;</span></li><li><span>le message d’erreur affiché.</span></li></ul><p><strong><span>Ne publiez jamais votre PIN, vos clés privées ou des conversations personnelles.</span></strong></p><h2><span>Liens utiles</span></h2><ul><li><a href="https://github.com/btalal/TTalk/releases"><span><span><span>Téléchargements et releases</span></span></span></a></li><li><a href="https://github.com/btalal/TTalk#readme"><span><span><span>Présentation du projet</span></span></span></a></li><li><a href="https://github.com/btalal/TTalk/blob/main/ttalk/docs/MOBILE_INSTALL.md"><span><span><span>Guide d’installation mobile</span></span></span></a></li><li><a href="https://github.com/btalal/TTalk/blob/main/ttalk/server/README.md"><span><span><span>Héberger un relais</span></span></span></a></li><li><a href="https://github.com/btalal/TTalk/blob/main/ttalk/docs/SECURITY.md"><span><span><span>Modèle de sécurité</span></span></span></a></li></ul><!--EndFragment-->
</body>
</html>TTalk — Guide d’utilisation
TTalk est une messagerie simple, chiffrée de bout en bout, pour Windows et Android.

Elle permet d’échanger des messages et des fichiers, de créer des groupes et de retrouver ses contacts et son historique après un redémarrage.
Versions disponibles
Plateforme	Statut	Téléchargement
Windows 10/11 x64	Version stable 0.5.0	[Télécharger le ZIP Windows](https://github.com/btalal/TTalk/releases/download/v0.5.0-windows/ttalk-windows-x64.zip)
Android 7.0 et versions ultérieures	Version stable 0.5.0	[Télécharger l’APK Android signé](https://github.com/btalal/TTalk/releases/download/android-v0.5.0/ttalk-android.apk)
iPhone sous iOS 15 et versions ultérieures	Préversion, à valider sur appareil réel	[Consulter le guide mobile](https://github.com/btalal/TTalk/blob/main/ttalk/docs/MOBILE_INSTALL.md)


Installer TTalk
Sur Windows
1. Téléchargez l’archive ZIP.
2. Extrayez tout son contenu dans un dossier.
3. Lancez TTalk.exe depuis ce dossier.
4. Conservez le dossier app à côté du lanceur : il contient les composants nécessaires.
Sur Android
1. Téléchargez ttalk-android.apk.
2. Ouvrez le fichier sur votre téléphone.
3. Autorisez cette source d’installation si Android le demande.
4. Suivez les instructions affichées.
Pour mettre à jour la préversion Android, installez le nouvel APK sans désinstaller TTalk, afin de conserver vos données.

Les fichiers portant la mention unsigned et les archives Source code ne sont pas les applications à installer.
Premier démarrage
1. Créer votre code PIN
Le code PIN protège le coffre local contenant vos conversations. Choisissez un code suffisamment long et conservez-le en lieu sûr.

Il n’existe pas de procédure de récupération du PIN oublié. Ne supprimez pas les données de l’application pour tenter de le réinitialiser : vous risqueriez de perdre votre historique et votre identité.
2. Configurer le relais
Le relais est le serveur qui met les appareils en communication et conserve temporairement les messages chiffrés destinés aux appareils déconnectés.
- Il doit être accessible lorsque vous souhaitez communiquer.
- Les participants doivent utiliser le même relais.
- Utilisez l’adresse HTTPS fournie par la personne qui administre le service.
- Avec un relais hébergé, aucun PC personnel ne doit rester allumé en permanence.
Le relais transporte les messages sans disposer des clés nécessaires pour déchiffrer leur contenu. Il peut toutefois observer des informations de connexion, de routage, de taille et d’horaire.
3. Appairer un contact
1. Un participant génère un code à six caractères dans TTalk.
2. L’autre saisit ce code dans « Appairer un contact ».
3. Les appareils échangent leurs clés publiques.
4. Comparez vos numéros de sécurité, par exemple en personne ou par téléphone, pour vérifier l’identité du contact.
Chaque appareil possède sa propre identité et doit être appairé séparément.
Messages, fichiers et groupes
Conversations
Les messages sont chiffrés sur l’appareil de l’expéditeur et déchiffrés sur celui du destinataire. Les contacts et l’historique sont conservés localement.
Pièces jointes
TTalk permet d’envoyer des fichiers d’une taille maximale de 5 Mo.

Les fichiers reçus sont chiffrés pendant leur transfert, puis enregistrés en clair après déchiffrement. Leur protection dépend ensuite de la sécurité de l’appareil et de leur emplacement de stockage.
Groupes
Les groupes permettent de réunir plusieurs participants. L’application affiche les événements de participation et permet au propriétaire de transférer la propriété à un autre membre.
Réception lorsque l’application est fermée
Sur Android, les notifications push et la réception permanente en arrière-plan ne sont pas intégrées. La réception reprend à l’ouverture de TTalk et à sa reconnexion au relais.

Les messages en attente sont conservés par le relais pendant sept jours au maximum, sous réserve des quotas disponibles. Cette file d’attente ne remplace pas une sauvegarde de vos conversations.
Sécurité : les bonnes pratiques
- Comparez les numéros de sécurité lors de l’appairage.
- Utilisez un relais accessible en HTTPS.
- Protégez votre appareil et choisissez un PIN suffisamment long.
- Téléchargez les applications depuis les releases officielles.
- Conservez les données de TTalk : leur suppression peut entraîner la perte de l’identité et de l’historique.
- Gardez à l’esprit que le chiffrement ne protège pas une conversation affichée sur un appareil déjà déverrouillé ou compromis.
TTalk utilise X25519, HKDF-SHA256 et AES-256-GCM. Le projet n’est pas une implémentation de Signal et n’a pas fait l’objet d’un audit cryptographique indépendant.
Résoudre les problèmes courants
Problème	Vérifications
Impossible de joindre le relais	Vérifiez Internet, l’adresse configurée et la disponibilité du serveur.
Un contact ne reçoit pas un message	Vérifiez qu’il utilise le même relais, puis demandez-lui d’ouvrir TTalk.
Le code d’appairage ne fonctionne pas	Générez un nouveau code et vérifiez sa saisie.
Windows ne lance pas l’application	Extrayez entièrement le ZIP et conservez le dossier app avec TTalk.exe.
Android refuse l’installation	Utilisez l’APK signé et autorisez la source d’installation.
L’envoi d’un fichier échoue	Vérifiez sa taille, la connexion et les éventuels messages de quota.


Sur un réseau d’établissement, les connexions HTTPS/WebSocket peuvent être filtrées. Contactez l’administrateur réseau si nécessaire.
Signaler un problème
Ouvrez un ticket dans les [Issues du projet](https://github.com/btalal/TTalk/issues) en précisant :
- la version de TTalk ;
- votre version de Windows ou d’Android ;
- les étapes permettant de reproduire le problème ;
- le message d’erreur affiché.
Ne publiez jamais votre PIN, vos clés privées ou des conversations personnelles.
Liens utiles
- [Téléchargements et releases](https://github.com/btalal/TTalk/releases)
- [Présentation du projet](https://github.com/btalal/TTalk#readme)
- [Guide d’installation mobile](https://github.com/btalal/TTalk/blob/main/ttalk/docs/MOBILE_INSTALL.md)
- [Héberger un relais](https://github.com/btalal/TTalk/blob/main/ttalk/server/README.md)
- [Modèle de sécurité](https://github.com/btalal/TTalk/blob/main/ttalk/docs/SECURITY.md)