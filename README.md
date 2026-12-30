# n8n PFE Application Automator

Workflow **n8n** permettant d'automatiser l'envoi de candidatures de stage PFE personnalisées à partir d'un fichier CSV, en utilisant un LLM (via OpenRouter / OpenAI API) pour rédiger chaque email et l'API Gmail pour envoyer la candidature avec le CV en PDF.

![Workflow Architecture](assets/workflow_screenshot.png)

## Stack technique
- **Orchestration** : n8n (local)
- **LLM** : OpenRouter / OpenAI Chat Model (`nvidia/nemotron-3.5-lightning:free`)
- **Email** : Gmail API (OAuth2, envoi direct sans attribution n8n)
- **Données** : CSV parsing + pièce jointe binaire PDF

## Fonctionnalités clés
- Lecture dynamique d'un fichier CSV d'offres de stage.
- Génération d'un email personnalisé en français via `Basic LLM Chain` selon le poste et l'entreprise.
- Jointure automatique du CV en PDF (`cv_attachment`).
- Boucle (`Loop Over Items`) avec temporisation (`Wait` 90s) entre chaque envoi.

## Comment importer le workflow
1. Dans n8n, créez un nouveau workflow → menu `...` → **Import from File**.
2. Sélectionnez `workflow/pfe_automation_workflow.json`.
3. Configurez vos propres credentials sur les nœuds **OpenAI Chat Model** et **Send a message (Gmail)**.
4. Mettez à jour le chemin `/path/to/your/.n8n-files/` avec le dossier local autorisé de votre instance n8n et placez-y votre CV ainsi que votre CSV.
