#Quel est le point d'entrée de l'application ? 
# le Dockerfile n'en définit pas. Ils sont hérités de l'image nginx

#Quelle commande va s'executer au démarrage du conteneur ?
#la commande  COPY index.html /usr/share/nginx/html/


#Modifier le contenu de votre de fichier index.html et redéployer à nouveau le conteneur.
#Que pouvez-vous observer ?
# la page ne change pas tant que l'image n'a pas ete reconstruit , une fois l'image  reconstruit le site a ete automatiquement mis a jour

#Pourquoi n'avons-nous pas utilisé EXPOSE ?
# ce conteneur n'écoute sur aucun port


#Le curl : vous récupérez la page du frontend. Le conteneur toolbox atteint le frontend via l'IP de l'hôte et le port publié 8080.

