# Rapport d'analyse statique - DivaApplication

## Informations générales
- **Date d'analyse :** 2026-02-25  
- **Analyste :** Ziad Daber  
- **APK analysé :** DivaApplication.apk  
- **Version :** 1.0 (versionCode: 1)  
- **Provenance :** Non renseignée  
- **Outils utilisés :** JADX GUI v1.5.3, dex2jar (dex-tools) v2.4, JD-GUI (version non renseignée)

## Résumé exécutif
Cette analyse statique a révélé **4 vulnérabilités potentielles** dans l'application **DivaApplication**.  
Les principales préoccupations concernent : **l’activation du mode debug**, **l’exposition d’un ContentProvider**, et **la présence de points d’entrée via intent-filters**.  
Le niveau de risque global est évalué comme **Élevé**.

Actions prioritaires recommandées :
1. **Désactiver le mode debug** (`android:debuggable="true"`) pour les builds distribués.
2. **Restreindre l’accès au ContentProvider exporté** (désactiver `exported` ou ajouter des permissions/contrôles d’accès).
3. **Revoir les activités exposées via intent-filters** et implémenter des validations/contrôles d’accès stricts.

## Constats détaillés

### Constat #1 : Application en mode debug
**Sévérité :** Élevée  
**Description :** L’application est compilée/exécutée avec l’attribut `android:debuggable="true"` dans le manifeste.  
**Localisation :** `AndroidManifest.xml` → balise `<application android:debuggable="true">`  
**Impact potentiel :** Augmente la surface d’attaque (inspection facilitée, logs plus accessibles, analyse/débogage simplifiés, risques accrus en environnement réel).  
**Remédiation recommandée :** Mettre `android:debuggable="false"` pour les versions de production et s’assurer que les builds release ne contiennent pas d’options de debug.

### Constat #2 : ContentProvider exporté (exposition inter-app)
**Sévérité :** Élevée  
**Description :** Le provider `NotesProvider` est déclaré avec `android:exported="true"`, permettant potentiellement à d’autres applications d’y accéder via son authority.  
**Localisation :** `AndroidManifest.xml` →  
`<provider android:name="jakhar.aseem.diva.NotesProvider" android:exported="true" android:authorities="jakhar.aseem.diva.provider.notesprovider" />`  
**Impact potentiel :** Accès non autorisé à des données (lecture/écriture) via `content://jakhar.aseem.diva.provider.notesprovider` si aucun contrôle n’est appliqué côté provider.  
**Remédiation recommandée :** 
- Mettre `android:exported="false"` si l’accès inter-app n’est pas requis, ou  
- Définir `android:permission`, `android:readPermission` et `android:writePermission`, et implémenter des contrôles d’accès côté code.

### Constat #3 : Activités exposées via intent-filters (points d’entrée)
**Sévérité :** Moyenne  
**Description :** Deux activités possèdent des intent-filters avec des actions personnalisées, créant des points d’entrée externes.  
**Localisation :** `AndroidManifest.xml` →  
- `jakhar.aseem.diva.APICredsActivity` (`action="jakhar.aseem.diva.action.VIEW_CREDS"`)  
- `jakhar.aseem.diva.APICreds2Activity` (`action="jakhar.aseem.diva.action.VIEW_CREDS2"`)  
**Impact potentiel :** Risque d’Intent Injection (extras malveillants, déclenchement non autorisé de comportements, exposition de données) si les activités ne valident pas l’appelant ni les paramètres.  
**Remédiation recommandée :** 
- Ajouter des contrôles d’accès (permissions, vérification de l’appelant, authentification interne),  
- Valider strictement les données reçues via Intent (extras/data URI),  
- Définir explicitement `android:exported="false"` si non nécessaire.

### Constat #4 : Accès au stockage externe (lecture/écriture)
**Sévérité :** Moyenne  
**Description :** L’application demande l’accès en lecture et écriture au stockage externe.  
**Localisation :** `AndroidManifest.xml` →  
- `android.permission.READ_EXTERNAL_STORAGE`  
- `android.permission.WRITE_EXTERNAL_STORAGE`  
**Impact potentiel :** Augmente les risques de fuite/modification de données, et l’application peut devenir dépendante d’un stockage moins sécurisé (exposition à d’autres apps, sauvegardes, extraction).  
**Remédiation recommandée :** Minimiser les permissions, utiliser le stockage interne quand possible, ou passer à des mécanismes modernes (Scoped Storage) et limiter les accès strictement nécessaires.

## Annexes

### Permissions demandées
- `android.permission.WRITE_EXTERNAL_STORAGE`
- `android.permission.READ_EXTERNAL_STORAGE`
- `android.permission.INTERNET`

### Composants exportés / exposés
**Exporté explicitement :**
- `jakhar.aseem.diva.NotesProvider` (`android:exported="true"`, authority: `jakhar.aseem.diva.provider.notesprovider`)

**Avec intent-filter :**
- `jakhar.aseem.diva.MainActivity` (MAIN/LAUNCHER)
- `jakhar.aseem.diva.APICredsActivity` (`jakhar.aseem.diva.action.VIEW_CREDS`)
- `jakhar.aseem.diva.APICreds2Activity` (`jakhar.aseem.diva.action.VIEW_CREDS2`)

### Paramètres de sécurité vérifiés
- `android:debuggable="true"` : Présent  
- `android:usesCleartextTraffic="true"` : Absent  
