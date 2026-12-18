### Partie 4 — Script de déploiement

- **Pourquoi ne rien télécharger si le modèle est déjà dans Ollama ?**
  Pour éviter de retélécharger inutilement 2 Go depuis S3 et gagner du temps. Pour un **retour en arrière (rollback)**, c'est très pratique : si l'ancienne version (ex. `v1`) est toujours présente dans Ollama, le pipeline peut rebasculer dessus quasi instantanément sans attente réseau.

- **Que se passe-t-il si `MODEL_SHA256` ne correspond pas ? Le `.env` est-il modifié ?**
  Le fichier téléchargé est immédiatement supprimé (`rm -f "$FICHIER"`), un message d'erreur s'affiche et le script s'arrête avec `exit 1`. Le fichier `.env` **n'est pas modifié**, car le script s'arrête avant la partie qui met à jour `.env`.

- **Pourquoi créer le modèle sous le nom `eps-assistant:v1` plutôt que `eps-assistant` ?**
  Pour **versionner** les modèles et pouvoir faire coexister plusieurs versions en même temps dans Ollama (`v1`, `v2`, etc.). Cela évite d'écraser l'ancienne version lors d'une mise à jour et permet de revenir facilement en arrière en changeant simplement `MODEL_VERSION`.
  Voie B — Le modèle Colab de l'enseignant
sh-5.2$ sudo -i
[root@ip-172-31-26-123 ~]# REGISTRE=llm-lab-modeles-$(aws sts get-caller-identity --query Account --output text)
curl -L -o /opt/llm/v2.gguf "https://drive.usercontent.google.com/download?id=16ilyzPGJ2xw_568YbYY-nm3kkQiP41Iy&export=download&confirm=t"
sha256sum /opt/llm/v2.gguf
aws s3 cp /opt/llm/v2.gguf s3://$REGISTRE/mon-assistant/v2/model.gguf
rm /opt/llm/v2.gguf
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100  1.87G 100  1.87G   0      0 108.7M      0   00:17   00:17         126.8M
1c66c4ac937f76944c3869f77be4f8bb3ec16ecbe4d4655494d175ea97e9bc02  /opt/llm/v2.gguf
upload: ../opt/llm/v2.gguf to s3://llm-lab-modeles-306155154613/mon-assistant/v2/model.gguf
rm: remove regular file '/opt/llm/v2.gguf'? 

partie 1 :
