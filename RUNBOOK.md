# Runbook d'astreinte — Plateforme de supervision

Ce document liste, pour chaque alerte configurée dans Prometheus/Alertmanager, sa signification, ses causes probables et les premiers gestes à effectuer en cas de déclenchement.

---

## InstanceDown

**Signification** : une instance surveillée (VM ou service) ne répond plus aux requêtes de Prometheus (`up == 0`) depuis plus d'1 minute.

**Causes probables**
- La VM est éteinte, en panne, ou en cours de redémarrage
- Le service exporter (node_exporter, cAdvisor...) est arrêté ou a crashé
- Coupure réseau entre Prometheus et l'instance
- Pare-feu bloquant le port de l'exporter

**Premiers gestes**
1. Identifier l'instance en cause via le label `instance` de l'alerte
2. Vérifier si la VM répond au ping : `ping <instance>`
3. Si elle répond, se connecter en SSH et vérifier le service concerné : `docker ps` (le conteneur exporter tourne-t-il ?)
4. Si le service est arrêté, le redémarrer : `docker start <nom_du_conteneur>` ou `docker compose up -d`
5. Si la VM ne répond pas du tout, la redémarrer depuis VirtualBox
6. Vérifier ensuite sur `/targets` dans Prometheus que la cible repasse "up"

---

## ServiceHTTPDown

**Signification** : une sonde HTTP(S) blackbox échoue depuis plus d'1 minute (`probe_success == 0`) — le service web surveillé ne répond pas correctement.

**Causes probables**
- Le service web (Grafana, Prometheus...) est arrêté ou a crashé
- Mauvaise configuration réseau ou port fermé
- Certificat TLS invalide (pour les cibles HTTPS)
- Timeout réseau ou service surchargé

**Premiers gestes**
1. Identifier le service et son URL via le label `instance`
2. Tester manuellement l'accès : `curl -I <url>` (ou `curl -Ik` pour HTTPS)
3. Vérifier que le conteneur du service tourne : `docker ps`
4. Consulter les logs du service : `docker logs <nom_du_conteneur> --tail 50`
5. Redémarrer le service si besoin : `docker compose up -d --force-recreate <service>`
6. Vérifier la sonde blackbox elle-même si le problème persiste : `docker logs blackbox-exporter`

---

## CPUUsageEleve

**Signification** : l'utilisation CPU dépasse 80% depuis plus de 2 minutes sur une instance.

**Causes probables**
- Charge applicative inhabituelle (pic de trafic, traitement lourd)
- Processus bloqué en boucle infinie
- Trop de conteneurs sur une même VM
- Tâche cron ou script mal optimisé

**Premiers gestes**
1. Se connecter en SSH sur l'instance concernée
2. Identifier les processus consommateurs : `top` ou `htop`
3. Si un conteneur est en cause : `docker stats` pour voir sa consommation
4. Vérifier s'il s'agit d'un pic ponctuel (regarder l'historique sur le dashboard Node Exporter Full) ou d'une tendance durable
5. Si un processus est bloqué, l'arrêter proprement puis investiguer les logs
6. Si la charge est légitime et durable, envisager d'augmenter les ressources de la VM

---

## MemoryUsageEleve

**Signification** : l'utilisation mémoire dépasse 85% depuis plus de 2 minutes sur une instance.

**Causes probables**
- Fuite mémoire d'une application ou d'un conteneur
- Cache applicatif mal configuré
- Trop de services sur une même VM pour sa RAM disponible
- Pic de charge légitime

**Premiers gestes**
1. Se connecter en SSH sur l'instance concernée
2. Vérifier l'utilisation détaillée : `free -h`
3. Identifier les processus/conteneurs les plus gourmands : `docker stats` ou `top` (trié par mémoire avec `Shift+M`)
4. Si un conteneur semble avoir une fuite mémoire, le redémarrer : `docker restart <nom_du_conteneur>`
5. Vérifier les logs applicatifs pour une éventuelle boucle ou fuite : `docker logs <nom_du_conteneur> --tail 100`
6. Si récurrent, envisager d'augmenter la RAM de la VM ou d'ajouter des limites mémoire aux conteneurs (`mem_limit` dans docker-compose)

---

## DiskUsageEleve

**Signification** : l'utilisation disque dépasse 85% sur un point de montage d'une instance.

**Causes probables**
- Logs applicatifs ou système qui grossissent sans rotation
- Accumulation d'images/conteneurs Docker inutilisés
- Fichiers temporaires jamais nettoyés
- Base de données ou volume qui grossit naturellement

**Premiers gestes**
1. Se connecter en SSH sur l'instance concernée (donnée par le label `instance`)
2. Confirmer et localiser : `df -h` (voir le label `mountpoint` de l'alerte)
3. Trouver les gros dossiers : `du -sh /* 2>/dev/null | sort -rh | head -10`
4. Nettoyer les images/conteneurs Docker inutilisés : `docker system prune -a`
5. Vérifier et nettoyer les logs anciens : `journalctl --vacuum-time=7d`, ou purger `/var/log/*.log` volumineux
6. Si le problème est récurrent, mettre en place une rotation de logs (`logrotate`) ou augmenter la taille du disque

---

## HTTP5xxErrorRate

**Signification** : un service surveillé renvoie un code d'erreur serveur (5xx) depuis plus d'1 minute.

**Causes probables**
- Bug applicatif ou exception non gérée côté serveur
- Service dépendant (base de données, API externe) indisponible
- Configuration invalide déployée récemment
- Surcharge du service (trop de requêtes simultanées)

**Premiers gestes**
1. Identifier le service et le code d'erreur exact via les labels de l'alerte
2. Consulter les logs applicatifs du service au moment de l'incident (via le dashboard "Logs & Metriques - Correlation" dans Grafana pour corréler avec les métriques)
3. Vérifier si un déploiement récent a eu lieu (rollback si c'est la cause)
4. Vérifier les services dépendants (base de données, autres APIs) : sont-ils accessibles ?
5. Redémarrer le service si l'erreur semble transitoire : `docker compose restart <service>`
6. Si le taux d'erreur ne redescend pas, isoler le service (retirer du load balancer si applicable) le temps du diagnostic approfondi

---

## CertificateExpiringSoon

**Signification** : le certificat TLS d'un service HTTPS surveillé expire dans moins de 300 jours.

**Causes probables**
- Certificat auto-signé ou Let's Encrypt approchant de sa date d'expiration
- Renouvellement automatique non configuré ou en échec

**Premiers gestes**
1. Identifier le service concerné via le label `instance`
2. Vérifier la date d'expiration exacte : `openssl x509 -in <fichier.crt> -noout -enddate`
3. Pour un certificat auto-signé (comme celui de ce projet) : régénérer un nouveau certificat avec `openssl req -x509 -nodes -days 365 -newkey rsa:2048 ...`
4. Remplacer le fichier `.crt`/`.key` et redémarrer le service concerné
5. Pour un certificat Let's Encrypt en production, vérifier que le renouvellement automatique (certbot, cert-manager...) fonctionne correctement
6. Mettre à jour la date de test si nécessaire pour éviter une alerte permanente après renouvellement

---

## Notes générales

- Toutes les alertes sont routées par email via Alertmanager vers l'adresse configurée dans `alertmanager/alertmanager.yml`
- Chaque alerte envoie automatiquement un email `[RESOLVED]` une fois la condition redevenue normale
- Pour visualiser l'état de toutes les alertes en temps réel : `http://192.168.56.10:9090/alerts` (Prometheus) ou `http://192.168.56.10:9093` (Alertmanager)
- Pour une vue d'ensemble corrélant métriques et logs au moment d'un incident : dashboard **"Logs & Metriques - Correlation"** dans Grafana
