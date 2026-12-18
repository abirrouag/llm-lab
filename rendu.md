### Partie 4 — Script de déploiement

- **Pourquoi ne rien télécharger si le modèle est déjà dans Ollama ?**
  Pour éviter de retélécharger inutilement 2 Go depuis S3 et gagner du temps. Pour un **retour en arrière (rollback)**, c'est très pratique : si l'ancienne version (ex. `v1`) est toujours présente dans Ollama, le pipeline peut rebasculer dessus quasi instantanément sans attente réseau.

- **Que se passe-t-il si `MODEL_SHA256` ne correspond pas ? Le `.env` est-il modifié ?**
  Le fichier téléchargé est immédiatement supprimé (`rm -f "$FICHIER"`), un message d'erreur s'affiche et le script s'arrête avec `exit 1`. Le fichier `.env` **n'est pas modifié**, car le script s'arrête avant la partie qui met à jour `.env`.

- **Pourquoi créer le modèle sous le nom `eps-assistant:v1` plutôt que `eps-assistant` ?**
  Pour **versionner** les modèles et pouvoir faire coexister plusieurs versions en même temps dans Ollama (`v1`, `v2`, etc.). Cela évite d'écraser l'ancienne version lors d'une mise à jour et permet de revenir facilement en arrière en changeant simplement `MODEL_VERSION`.
