---
title: paperless-mcp
kind: Serveur MCP
summary: Donne aux assistants IA comme Claude Code l'accès à une archive Paperless-ngx pour rechercher, lire, envoyer et classer des documents, avec des garde-fous contre l'injection de prompt.
repo: gabriel-detassigny/paperless-mcp
tags: [Python, MCP, LLM, Docker, Pydantic]
order: 3
featured: true
---

## Le problème

Je range mes factures, reçus et courriers dans une archive [Paperless-ngx](https://docs.paperless-ngx.com/) auto-hébergée. Pour répondre à une question comme « combien de TVA ai-je payée sur l'hébergement le trimestre dernier ? », il faut chercher à la main. Pour classer les nouvelles factures reçues par e-mail, il faut télécharger chaque pièce jointe, l'envoyer et l'étiqueter.

Un assistant IA peut faire les deux, mais il n'a pas accès à l'archive. Le [Model Context Protocol](https://modelcontextprotocol.io) (MCP) est le standard qui permet de lui donner cet accès.

## L'approche

paperless-mcp est un serveur MCP écrit en Python avec le SDK MCP officiel. Il expose onze outils pour rechercher, lire le texte OCR, envoyer des documents, modifier leurs métadonnées et gérer étiquettes, correspondants et types de documents. Il expose aussi une ressource : la liste de toutes les étiquettes, que l'utilisateur peut joindre comme contexte.

- **Pensé pour la fenêtre de contexte du modèle :** la recherche renvoie des résumés compacts avec un court extrait, pas des documents entiers. Les longs textes OCR se lisent par fenêtres. Les étiquettes sont renvoyées avec leur nom, donc le modèle n'a pas besoin d'appels supplémentaires.
- **Un flux de bout en bout :** associé à un serveur MCP de messagerie, Claude Code trouve des factures dans une boîte mail, enregistre les pièces jointes, les envoie avec les bonnes étiquettes et le bon correspondant, et suit le traitement en arrière-plan de Paperless jusqu'à ce que les documents soient prêts.
- **Deux transports :** stdio pour un assistant local, ou Streamable HTTP protégé par un jeton. Le serveur HTTP est sans état : il fonctionne derrière n'importe quel reverse proxy et peut tourner en plusieurs réplicas. Une image Docker l'exécute avec un utilisateur non root.

## Sécurité

Le modèle choisit les arguments des outils après avoir lu du texte qu'un attaquant peut contrôler, comme le corps d'un e-mail ou le texte OCR d'un document. Le serveur traite donc chaque argument comme non fiable :

- **Envois :** uniquement des chemins absolus situés dans un dossier autorisé, une fois les liens symboliques et les `..` résolus. Les fichiers sont identifiés par leur signature, pas par leur extension : une clé privée renommée `facture.pdf` est refusée.
- **Modifications :** limitées aux métadonnées. Les étiquettes sont ajoutées ou retirées, jamais remplacées en bloc, donc une liste partielle ne peut pas effacer les autres. Chaque modification renvoie les valeurs précédentes pour pouvoir l'annuler, et est signalée comme destructive pour que l'assistant puisse demander confirmation.
- **Étiquettes :** supprimées uniquement si aucun document ne les utilise. Les doublons sont refusés, sans tenir compte de la casse.
- **HTTP :** le serveur refuse d'écouter au-delà de localhost sans jeton, comparé en temps constant et jamais journalisé. Les en-têtes Host peuvent être restreints.

## Ingénierie

La couche MCP est séparée du client de l'API Paperless, ce qui permet de tester la logique métier sans transport. Le projet compte plus de 120 tests pytest avec HTTP simulé, mypy en mode strict et Ruff. GitHub Actions les exécute sous Python 3.12 et 3.13, et vérifie que l'image Docker refuse de démarrer sans jeton et répond à son contrôle de santé.
