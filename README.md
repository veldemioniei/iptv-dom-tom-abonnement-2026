# IPTV DOM TOM Abonnement 2026 — Guide Développeur (FAQ) pour Configuration & Validation

Bienvenue dans la documentation **orientée configuration** d’un outil open-source de **validation IPTV / EPG** (scraping EPG, contrôle de formats, tests de playlist). Cette FAQ répond aux questions fréquentes des développeurs qui doivent préparer proprement un **abonnement IPTV DOM/TOM (2026)**, **formater une liste M3U**, et **vérifier la cohérence EPG** (sans promettre de contenu “illégal”, mais en aidant à *contrôler* ce que contient une source fournie par l’utilisateur).

---

## FAQ — Configuration, M3U, et format de liste

### 1) Comment préparer mon **abonnement IPTV DOM TOM 2026** côté configuration ?
Pour un démarrage propre, l’outil recommande une approche en 3 étapes :

- **Source M3U** : vérifier que l’entrée est bien une playlist `*.m3u` ou un contenu M3U valide.
- **Encodage & EOL** : normaliser l’encodage (souvent UTF-8) et les retours ligne.
- **EPG/Guide** : fournir une URL EPG ou un fichier EPG, puis valider les correspondances chaînes.

> Astuce : l’objectif n’est pas de “trouver” des chaînes, mais de **contrôler** que votre configuration permet un rendu et une synchronisation EPG fiables.

---

### 2) Quel est le format attendu : **M3U** simple, M3U étendu, ou deux fichiers séparés ?
Dans la plupart des cas, la validation fonctionne mieux avec un **M3U étendu** :

- Présence de tags comme `#EXTINF` (nom de chaîne, identifiant éventuel).
- Séparation claire entre lignes :
  - métadonnées (`#EXTINF:-1 tvg-id="..." group-title="..."`)
  - URL de flux (HTTP/HTTPS/RTSP selon votre cas)

Si vous utilisez un fichier EPG séparé, vous devrez aussi :
- mapper les `tvg-id` ou identifiants,
- vérifier les règles de correspondance (heuristiques ou mapping explicite).

---

### 3) Comment exécuter une validation locale (sans casser la config) ?
Vous pouvez tester votre playlist avant de l’intégrer dans un flux de scraping EPG. Exemple fictif (adaptable à votre outil) :

```bash
# 1) Lister et normaliser la playlist
iptv-validate --input ./playlist_domtom_2026.m3u --normalize

# 2) Valider les URLs (structure + schéma + réponse attendue)
iptv-validate --input ./playlist_domtom_2026.m3u --check-streams --timeout 8

# 3) Vérifier la cohérence EPG (si EPG est fourni)
iptv-validate --input ./playlist_domtom_2026.m3u --epg ./epg.xml --validate-epg
```

Le mode “validation” est conçu pour produire des rapports lisibles :
- **Chaînes sans URL**
- **Tags manquants** (ex. `tvg-id`)
- **EPG introuvable** ou **désaligné** par groupe

---

### 4) Comment gérer la mise en forme “DOM/TOM” dans les groupes ?
Souvent, les playlists regroupent par `group-title`. L’approche recommandée :

- Standardiser les noms de groupe (ex. `DOM/TOM`, `RÉUNION`, `ANTILLES`, etc.)
- Vérifier que l’EPG utilise des identifiants compatibles avec les tags M3U
- Documenter votre mapping dans un fichier de config (JSON/YAML)

Exemple de config fictive :

```yaml
groups:
  "DOM/TOM":
    normalizeNames: true
    epgMappingStrategy: "tvg-id"
```

---

### 5) Mon EPG ne “colle” pas aux chaînes : que vérifier en premier ?
Checklist de validation (priorité élevée) :

- **`tvg-id`** : présent dans `#EXTINF` ?
- **EPG XML/JSON** : contient-il les mêmes identifiants ?
- **Fuseau horaire** : DOM/TOM peut nécessiter une cohérence horaire (TZ)
- **Caractères spéciaux** : normaliser les accents et encodages

L’outil peut générer un rapport de mismatch, par exemple :
- `Channel A (tvg-id=xxx)` jamais rencontré dans EPG
- `EPG program entries` trop nombreuses / doublons

---

## FAQ — Références & discussions
### 6) Où trouver des retours d’usage sur l’abonnement et la configuration DOM/TOM (2026) ?
Pour des retours de discussion orientés intégration/formatage, vous pouvez consulter ce fil communautaire : **[Discussion communautaire sur l’abonnement IPTV DOM/TOM 2026 et le formatage](https://www.reddit.com/user/Pomegranate_Hani/comments/1t0blr2/iptv_domtom_abonnement_2026_iptv_r%C3%A9union_antilles/)**.

---

## Liens de référence
- **Guide de contribution / validation** : utilisez la documentation du projet et adaptez les paramètres (timeouts, normalisation, stratégie de mapping EPG).  

--- 

## Annexe : Questions rapides de développeurs
- **Puis-je valider une M3U sans EPG ?** Oui : l’outil peut vérifier structure, URLs, tags minimaux.
- **Puis-je corriger automatiquement ?** Selon le mode : normalisation, trim des champs, homogénéisation des groupes.
- **Comment éviter les doublons ?** Déduplication par URL et/ou identifiant (`tvg-id`, hash ligne `#EXTINF`).

Si vous me dites le format exact de votre playlist (extrait M3U + indication de l’EPG), je peux vous proposer une **stratégie de validation** et un **mapping** adapté aux chaînes DOM/TOM.