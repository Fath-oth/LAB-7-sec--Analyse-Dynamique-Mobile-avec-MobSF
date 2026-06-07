# Rapport de Laboratoire 7 : Évaluation Dynamique de Sécurité Mobile avec MobSF

**Cible d'évaluation :** Application DIVA (Damn Insecure and Vulnerable Android App) — `jakhar.aseem.diva`
**Plateforme d'analyse :** Mobile Security Framework (MobSF) v4.5.0
**Période d'exécution :** 25–27 Mai 2026

---

## 1. Objectifs de l'Évaluation

Ce laboratoire est dédié à l'analyse dynamique (runtime) d'une application Android reconnue pour ses failles d'implémentation. Les directives principales incluent :
* Le provisionnement d'un environnement Android émulé, exempt de Google Play Services, afin de garantir un accès privilégié (root).
* L'initialisation du framework MobSF au sein d'une architecture conteneurisée ou virtualisée (WSL2).
* L'injection et l'exécution de l'APK cible dans l'environnement de bac à sable.
* La surveillance en temps réel des flux d'exécution : interception des requêtes réseau (Proxy), surveillance des journaux système (Logcat) et instrumentation binaire.
* L'identification active de vulnérabilités critiques (OWASP Mobile Top 10) par manipulation des processus en cours d'exécution.

---

## 2. Architecture du Laboratoire

| Composant | Spécifications Techniques |
| :--- | :--- |
| **Hôte** | Windows 11 Home, PowerShell |
| **Backend MobSF** | WSL2 (Debian 12 Bookworm), Kernel Linux 6.6.114.1-microsoft, Python 3.13.12 |
| **Ressources Allouées** | 10 cœurs CPU, 20 threads, 15.44 Go RAM |
| **Émulateur Android** | Android Studio AVD (Medium_Phone:5554) |
| **Système Cible** | API Level 25 (Android 7.1), Architecture x86 |
| **Agent d'Instrumentation** | Frida Server v17.8.2 (`frida-server-17.8.2-android-x86`) |

---

## 3. Déploiement et Initialisation de l'Environnement

La préparation de la surface d'analyse nécessite une configuration spécifique pour autoriser l'instrumentation profonde.

**Préparation de l'Émulateur et Accès ADB**
Le choix s'est porté sur l'image AVD `Medium_Phone` exploitant l'API 25. L'utilisation d'une image de production (sans Google Play) est impérative pour maintenir les privilèges administrateur. Le redémarrage du démon ADB en mode root (`adb root`) et le remontage des partitions (`adb remount`) ont été effectués pour permettre l'altération du système de fichiers (installation du serveur Frida et des certificats).

**Lancement et Configuration de MobSF**
Le service MobSF a été démarré avec succès sous WSL2. L'interface d'administration centralise l'accès aux modules d'analyse. Suite à l'installation manuelle de l'APK via ADB (`adb install`), MobSF a procédé à la configuration automatisée de l'environnement runtime (processus de *MobSFying*). Cette étape inclut la compromission volontaire de l'environnement de test pour désactiver les sécurités natives d'Android, le déploiement du serveur Frida et la mise en place du proxy d'interception TLS.

---

## 4. Analyse Dynamique et Instrumentation (Frida)

Le module *Dynamic Analyzer* permet une interaction en direct avec les 13 challenges de l'application DIVA. L'analyse s'est concentrée sur les vecteurs de compromission suivants :

**Observation des Mécanismes de Stockage (Challenge 3)**
Lors de l'interaction avec le module *Insecure Data Storage - Part 1*, MobSF a révélé via son moniteur de fichiers que les identifiants saisis par l'utilisateur sont enregistrés sans protection. L'application écrit ces informations en clair dans les *SharedPreferences* et au sein d'une base de données SQLite non chiffrée, constituant une faille critique de confidentialité.

**Interception de Processus Cryptographiques**
L'injection du script Frida `crypto-aes-key` a permis de placer des hooks sur les méthodes `cipherDoFinal`. Cette technique permet d'extraire dynamiquement les vecteurs d'initialisation (IV) et les clés de chiffrement au moment exact de leur utilisation en mémoire, contournant ainsi toute tentative d'offuscation statique.

**Contournement d'Authentification par Hooking (Challenge 2)**
L'application tente de protéger un accès via une comparaison de chaînes de caractères (*Hardcoding Issues*). Au lieu de décompiler l'application, l'activation du script Frida d'interception des comparaisons (`String Compare`) a permis de monitorer l'activité de la classe `HardcodeActivity`. 
Lors de la saisie d'un mot de passe arbitraire (`key&`), Frida a intercepté l'appel système et extrait la variable de comparaison codée en dur : `vendorsecretkey`. L'accès au secret a été réalisé instantanément, démontrant l'efficacité redoutable de l'instrumentation dynamique.

---

## 5. Matrice des Vulnérabilités Détectées

| Vulnérabilité Identifiée | Challenge Associé | Méthode de Détection (Runtime) | Sévérité |
| :--- | :--- | :--- | :--- |
| **Secret codé en dur en mémoire** | Hardcoding Issues (Part 1) | Interception Frida (`String Compare`) | Critique |
| **Sauvegarde de données en clair** | Insecure Data Storage (Part 1) | MobSF File System Monitor | Critique |
| **Absence de validation TLS/SSL** | Global | Contournement Frida (SSL Pinning Bypass) | Élevée |
| **Contrôle d'intégrité défaillant** | Global | Contournement Frida (Root Detection Bypass) | Élevée |
| **Clés cryptographiques exposées** | Hardcoding Issues (Part 2) | Interception Frida (`crypto-aes-key`) | Élevée |
| **Activités vulnérables au lancement** | Access Control Issues | MobSF Exported Activity Tester | Moyenne |

---

## 6. Référentiel des Modules d'Analyse (Dynamic Analyzer)

| Fonctionnalité MobSF | Objectif Technique |
| :--- | :--- |
| **TLS/SSL Security Tester** | Validation de la chaîne de confiance et identification des vulnérabilités réseau. |
| **Exported Activity Tester** | Audit de la surface d'attaque liée à la manipulation des IPC et Intents. |
| **Activity Tester** | Énumération et exécution forcée des activités internes de l'application. |
| **Logcat Stream** | Monitoring en direct des fuites d'informations, crashs et logs de débogage. |
| **Get Dependencies** | Cartographie des composants tiers et librairies intégrées à l'environnement. |
| **Remove Root CA / Unset Proxy** | Restauration des paramètres réseau post-analyse. |

---

## 7. Synthèse

Ce laboratoire met en évidence l'apport indispensable de l'analyse dynamique dans l'évaluation de la sécurité mobile. L'association de MobSF et de Frida permet de s'affranchir des limitations de l'analyse statique (notamment face à l'offuscation) en interceptant les données directement au niveau de la JVM d'Android. 

L'application DIVA illustre concrètement les défaillances récurrentes recensées par l'OWASP Mobile. L'extraction de la clé secrète `vendorsecretkey` via le hook des comparaisons de chaînes confirme que tout secret embarqué dans le code client doit être considéré comme compromis par nature.
