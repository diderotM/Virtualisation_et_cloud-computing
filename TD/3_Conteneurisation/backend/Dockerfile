FROM debian:latest

# Outils de debug (netstat est fourni par le paquet net-tools)
RUN apt-get update && apt-get install -y bash htop vim net-tools
RUN useradd nonroot

USER nonroot
ENV OWNER=Diderot

# Pas de EXPOSE : ce conteneur n'écoute sur aucun port, il sert d'outil
CMD ["sleep", "3600"]

