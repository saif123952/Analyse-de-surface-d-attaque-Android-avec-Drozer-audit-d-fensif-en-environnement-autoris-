# Analyse-de-surface-d-attaque-Android-avec-Drozer-audit-d-fensif-en-environnement-autoris-

Préparation de l’environnement de travail

Cette capture montre l’accès au dossier Downloads depuis PowerShell ainsi que la vérification des fichiers présents avant le démarrage du laboratoire. Cette étape permet de préparer l’environnement et de s’assurer que les outils nécessaires au TP Android Security sont disponibles sur la machine hôte.
![](https://github.com/user-attachments/assets/0ae1f237-d7e6-4e68-b540-e701d864b562)

Installation de Drozer Agent et configuration ADB

Cette capture présente l’installation réussie de l’application Drozer Agent via la commande adb install drozer-agent.apk. Elle montre également l’échec d’installation de sieve.apk dû à une incompatibilité ABI avec l’émulateur Android utilisé. Enfin, le port forwarding ADB est configuré avec succès via adb forward tcp:31415 tcp:31415, permettant la communication entre Drozer et l’émulateur Android.
![](https://github.com/user-attachments/assets/a98bdbe8-18fc-4362-8865-40488e75306f)

Activation du serveur Drozer sur l’émulateur

Cette capture affiche l’application Drozer Agent ouverte sur l’émulateur Android avec l’option Embedded Server activée. Cette étape est essentielle pour permettre à la console Drozer de communiquer avec l’environnement Android de test.
![](https://github.com/user-attachments/assets/7cf52e9e-c93e-4289-b1ba-b63b69b75b0b)

Connexion réussie à la console Drozer

Cette capture montre une première erreur de connexion Drozer due à l’absence de port forwarding actif, suivie de la correction du problème et de l’établissement réussi de la connexion à la console Drozer v3.1.0. La communication entre la machine hôte et l’émulateur Android est désormais opérationnelle.
![](https://github.com/user-attachments/assets/43c976ef-1af3-43bf-8278-9d44fa1e018f)

Découverte des modules Drozer disponibles

Cette capture présente l’utilisation de la commande list dans Drozer afin d’identifier les modules disponibles. Les différents modules liés aux Activities, Services, Broadcast Receivers et Content Providers sont visibles et serviront aux étapes de cartographie de la surface d’attaque Android.
![](https://github.com/user-attachments/assets/637257a2-d53f-46b5-bfd2-98e87b0adf94)


Énumération des applications installées

Cette capture montre l’exécution de la commande run app.package.list permettant d’énumérer les applications installées sur l’émulateur Android. Cette phase permet d’identifier les applications potentiellement vulnérables disponibles pour les analyses de sécurité.
![](https://github.com/user-attachments/assets/19d88d77-11f7-43d6-82b4-0e7e3e6466c8)

Cartographie des composants exposés de l’application DIVA

Cette capture présente les résultats des commandes Drozer exécutées sur l’application DIVA (Damn Insecure and Vulnerable App). Plusieurs activités exportées sans permissions spécifiques ont été identifiées, notamment MainActivity, APICredsActivity et APICreds2Activity. Aucun service ni broadcast receiver exporté n’a été détecté. Un Content Provider nommé NotesProvider a également été identifié sans permissions explicites de lecture ou d’écriture.
![](https://github.com/user-attachments/assets/2051f843-e0c6-4db7-8ec1-af684811020f)


Analyse du manifeste Android et des Intent Filters

Cette capture affiche le contenu du fichier AndroidManifest.xml obtenu via Drozer. L’analyse révèle plusieurs permissions sensibles comme READ_EXTERNAL_STORAGE, WRITE_EXTERNAL_STORAGE et INTERNET. Le manifeste indique également que l’application est debuggable et que l’option allowBackup est activée. Les Intent Filters des activités exportées sont aussi visibles, indiquant des points d’entrée accessibles depuis d’autres applications Android.
![](https://github.com/user-attachments/assets/7b6a5898-cedf-4e47-a4de-b8d7bfdc7d20)


Vérification des URI accessibles du Content Provider

Cette capture montre l’analyse du Content Provider de l’application DIVA à l’aide du module scanner.provider.finduris. Plusieurs URI accessibles ont été identifiées, notamment :

content://jakhar.aseem.diva.provider.notesprovider/notes

Ces URI représentent des points d’accès potentiels aux données internes de l’application et augmentent la surface d’attaque si aucune protection supplémentaire n’est appliquée.
![](https://github.com/user-attachments/assets/3dc201e0-aee7-4b96-89c9-f97ef8f995bc)


Création de la structure de preuves

Cette capture présente la création du dossier preuves ainsi que des sous-dossiers dédiés aux différentes catégories d’analyse : activities, services, receivers, providers et manifest. Cette organisation permet une meilleure traçabilité et une documentation structurée des résultats du laboratoire.
![](https://github.com/user-attachments/assets/4d44dbaf-dbe4-4a5e-9b0e-41630bf0b13f)


Vérification de l’arborescence des preuves

Cette capture montre la commande tree preuves /F utilisée pour vérifier l’arborescence complète du dossier de preuves. Cette étape confirme la bonne organisation des éléments collectés pendant l’analyse de sécurité Android.
![](https://github.com/user-attachments/assets/37c6a1ca-94d5-496d-b1f0-dc01e5c97bec)
![](https://github.com/user-attachments/assets/2b41346d-6848-4870-b124-ecbdbc143209)
![](https://github.com/user-attachments/assets/9e0860b8-0faf-4812-a104-2a73f347f2dc)


Conclusion

Ce laboratoire a permis de réaliser une analyse défensive de la surface d’attaque Android à l’aide de l’outil Drozer dans un environnement autorisé. Les différentes étapes ont permis de configurer la communication entre la machine hôte et l’émulateur Android, d’identifier les composants exportés de l’application DIVA et d’évaluer les protections mises en place.

L’analyse a mis en évidence plusieurs activités exportées sans permissions spécifiques ainsi qu’un Content Provider potentiellement accessible sans restrictions explicites. Les Intent Filters, permissions Android et URI accessibles ont également été examinés afin d’évaluer les risques potentiels liés à l’exposition des composants Android.

Enfin, l’ensemble des preuves et observations a été organisé dans une structure documentaire claire afin d’assurer la traçabilité et la reproductibilité de l’analyse réalisée dans le cadre du laboratoire.
