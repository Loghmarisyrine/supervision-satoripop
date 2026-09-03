# Script de démonstration — Plateforme de supervision et d'alerting

Durée estimée : 15-20 minutes. Chaque étape correspond à un objectif du cahier des charges (Projet 03).

---

## 1. Présentation de l'architecture (2 min)

Ouvrir un schéma ou simplement énumérer :
- **Parc supervisé** : 3 VM (supervision, noeud01, noeud02)
- **Collecte métriques** : Prometheus + node_exporter (système) + cAdvisor (conteneurs) + blackbox_exporter (sondes HTTP/HTTPS)
- **Visualisation** : Grafana (3 dashboards + 1 dashboard de corrélation)
- **Logs** : Loki + Promtail sur les 3 machines
- **Alerting** : Alertmanager → notifications email

Montrer le `docker-compose.yml` et expliquer que toute la pile est versionnée et reconstructible.

---

## 2. Tour des dashboards Grafana (5 min)

Se connecter à `https://192.168.56.10:3000` (montrer le HTTPS avec certificat).

- **Node Exporter Full** : santé système (CPU, mémoire, disque) sur les 2 nœuds
- **Cadvisor exporter** : ressources par conteneur (variables Host/Container fonctionnelles)
- **Disponibilité des services** : statut en temps réel des endpoints surveillés
- **Logs & Metriques - Correlation** : montrer le panel CPU + panel Logs synchronisés — expliquer comment ça aide à diagnostiquer un incident (ex: pic CPU corrélé à des logs d'erreur au même instant)

---

## 3. Démonstration d'une panne réelle (5 min)

Choisir une alerte à démontrer en direct (la plus visuelle : **DiskUsageEleve** ou **InstanceDown**).

Exemple avec DiskUsageEleve :
1. Ouvrir `http://192.168.56.10:9090/alerts` côte à côte avec la boîte mail
2. Sur noeud01 : `fallocate -l 2G ~/bigfile.tmp`
3. Montrer l'alerte passer INACTIVE → PENDING → FIRING en direct
4. Montrer l'email reçu avec le détail (labels, description)
5. Ouvrir le `RUNBOOK.md` et montrer la section correspondante : "voici ce qu'un ingénieur d'astreinte ferait"
6. Nettoyer : `rm ~/bigfile.tmp`, montrer le retour à INACTIVE et l'email `[RESOLVED]`

---

## 4. Vue d'ensemble des alertes configurées (3 min)

Sur `http://192.168.56.10:9090/rules`, montrer les 7 règles :
- InstanceDown, ServiceHTTPDown, CPUUsageEleve, MemoryUsageEleve, DiskUsageEleve, HTTP5xxErrorRate, CertificateExpiringSoon

Préciser que chacune a été testée en conditions réelles (sauf CertificateExpiringSoon, validée par calcul de métrique).

---

## 5. Le Runbook (2 min)

Ouvrir `RUNBOOK.md` sur GitHub. Expliquer la structure : pour chaque alerte, signification / causes probables / premiers gestes. Insister sur l'utilité en astreinte réelle.

---

## 6. Le dépôt Git (2 min)

Montrer la structure du dépôt GitHub `supervision-satoripop` :
- Historique des commits (progression semaine par semaine)
- `.gitignore` protégeant les secrets (mot de passe Gmail, clé privée TLS)
- Fichiers d'exemple (`alertmanager.example.yml`) pour la reproductibilité

---

## 7. Conclusion (1 min)

Résumer ce qui a été livré par rapport au cahier des charges :
- ✅ Pile d'observabilité déployée et versionnée
- ✅ Tableaux de bord exportés et règles d'alerte testées sur pannes réelles
- ✅ Runbook d'astreinte

Ouvrir sur les pistes d'amélioration possibles (mentionnées mais non réalisées, pour montrer le recul pris sur le projet) :
- Étendre les dashboards à d'autres métriques (ex: disk usage détaillé par mountpoint)
- Passer à un certificat TLS signé par une autorité reconnue en production
- Ajouter Slack comme second canal de notification

