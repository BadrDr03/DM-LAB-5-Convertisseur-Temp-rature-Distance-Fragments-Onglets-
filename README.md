# DM-LAB-5-Convertisseur-Temp-rature-Distance-Fragments-Onglets-

Étape 1 — Création du projet
Créer un nouveau projet Android Studio :
Cliquer sur New Project → Empty Views Activity
Donner comme nom : ConverterTabsJava
Choisir le langage : Java
Sélectionner Minimum SDK : API 24 (Android 7.0)
Une fois créé, Android Studio génère automatiquement un dossier app avec les répertoires java, res, et manifests.

---

Étape 2 — Dépendances
Vérifier ou ajouter les dépendances nécessaires à la gestion des onglets et fragments.
Ouvrir build.gradle (Module: app) :
dependencies {
    implementation 'com.google.android.material:material:1.12.0'
    implementation 'androidx.viewpager2:viewpager2:1.0.0'
}
Explication :
material : fournit les composants modernes comme TabLayout et AlertDialog.
viewpager2 : permet de faire défiler des fragments horizontalement entre les onglets.

![Import OVA](https://github.com/user-attachments/assets/4057188d-42c5-47ac-8f30-67f5ac5b58bd)

---

Étape 4 — Classe principale (MainActivity)
Fichier :
java/com/example/converttabsjava/MainActivity.java


![Import OVA](https://github.com/user-attachments/assets/2db33bb2-fb52-4f7e-9c39-f43a192e9cbd)
