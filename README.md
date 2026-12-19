# CES Opportunity Hunter

Application web progressive (PWA) pour organiser la recherche de missions de volontariat du Corps européen de solidarité (CES).

## Ouvrir l’application

https://med440bam-create.github.io/ces-opportunity-hunter/

Sur iPhone : ouvrir le lien dans Safari, toucher **Partager**, puis **Sur l’écran d’accueil**.

## Fonctions

- Assistant de rédaction connecté à Gemini, Groq, OpenRouter ou à un serveur Ollama local.
- Profil personnel facultatif, enregistré dans le stockage local du navigateur.
- Génération de pistes d’organisations à explorer.
- Accès direct à la liste officielle des opportunités CES : https://youth.europa.eu/go-abroad/volunteering/opportunities_en
- Ajout manuel d’une annonce officielle avec son lien, sa durée, ses dates, ses critères et ses informations de financement.
- Préparation de brouillons d’e-mails, lettres de motivation et adaptation de CV à partir du profil local.
- Suivi des candidatures, dates de relance et export CSV / sauvegarde JSON.

## Important : limites de la recherche

L’application n’interroge pas automatiquement la base de données officielle du CES. Les suggestions générées par l’IA sont des **pistes non vérifiées**, pas des annonces actives. Il faut ouvrir l’annonce sur le portail officiel, vérifier les conditions et enregistrer son lien avant de préparer une candidature.

L’analyse IA ne consulte pas Internet et ne peut pas confirmer qu’une mission existe, qu’elle est encore ouverte ou qu’elle est financée. Les informations inconnues doivent rester « à vérifier ».

Aucun e-mail n’est envoyé automatiquement. L’application peut ouvrir Gmail avec un brouillon prérempli ; l’utilisateur vérifie puis envoie lui-même.

## Clés API et données personnelles

- Les clés API, le profil, les conversations et les opportunités sont enregistrés dans le stockage local du navigateur sur l’appareil utilisé.
- Les clés API ne sont pas envoyées à ce dépôt GitHub ; les requêtes IA partent directement vers le fournisseur sélectionné.
- Le stockage local du navigateur n’est pas un coffre-fort chiffré. Utiliser uniquement un appareil de confiance et ne pas partager le navigateur avec d’autres personnes.
- Les données locales ne sont pas synchronisées automatiquement entre appareils. Utiliser les fonctions de sauvegarde pour les transférer.
- Ne pas saisir de mot de passe, de donnée bancaire ou de document confidentiel dans le profil.

## Fournisseurs IA

Le modèle peut être modifié dans la barre API. Le modèle Gemini par défaut est `gemini-3.8-flash`. Les fournisseurs et leurs quotas gratuits peuvent changer ; vérifier les conditions actuelles chez le fournisseur.

## Données locales

Les opportunités et le suivi restent dans le navigateur. Exporter régulièrement le CSV ou la sauvegarde JSON depuis l’onglet **Suivi**. Effacer les données du site dans le navigateur peut supprimer ces informations.
