# Compte rendu TP PetitPanier — Groupe 11

**Systèmes utilisés :** Windows 11 + WSL2 (Ubuntu), Docker Desktop 4.101.0 (moteur Docker 29.10.1, containerd 2.4.2), Docker Compose v5.8.1, kubectl v1.37.3, kind v0.33.0 (nœud Kubernetes v1.37.0).

**Dépôt :** https://github.com/not4roma/Groupe-11. Il contient `Dockerfile`, `index.html`, `compose.yaml`, `k8s/deployment.yaml`, `k8s/service.yaml`, `pannes/` (les 3 fichiers corrigés), `.gitlab-ci.yml` (défi 7) et ce compte rendu. Les preuves sont dans le dossier [`captures/`](captures/).

> Les paliers 2.1 et 2.2 ont été commencés sur le PC d'un membre du groupe, puis le travail a été repris sur un second PC à partir du dépôt Git. Les images Docker ne sont pas versionnées dans Git : elles ont été reconstruites avec `docker build` à partir du Dockerfile.

---

## Palier 1 — Premiers pas Docker

**1.1 :** Le bloc **Client** correspond à la commande `docker` que l'on tape : elle se contente d'envoyer des ordres. Ici, c'est la version 29.10.1, sous Linux (WSL). Le bloc **Server** correspond au **moteur Docker** (dockerd avec containerd et runc), qui construit les images et fait réellement tourner les conteneurs. Ici, il est fourni par Docker Desktop 4.101.0. Un bloc Server absent veut dire que le client n'arrive pas à joindre le moteur : soit le moteur n'est pas démarré, soit l'utilisateur n'a pas le droit de lui parler. C'est ce qui nous est arrivé : `permission denied … /var/run/docker.sock`, avec seulement le bloc Client affiché. On l'a corrigé en ajoutant l'utilisateur au groupe `docker` (`sudo usermod -aG docker $USER`, puis `wsl --shutdown`).

![docker version](captures/1.1-docker-version.png)

**1.2 :** Dans `-p 8080:80`, **8080** est le port de **notre machine** (hôte) et **80** est le port **du conteneur**. On l'a vérifié par une panne réelle : le premier `docker run` a échoué avec `ports are not available: 0.0.0.0:8080`, car le port 8080 de la machine était déjà pris par Jenkins (service Windows `java.exe`). Le port 80 du conteneur, lui, était libre. Après l'arrêt de Jenkins, `docker ps` affichait `0.0.0.0:8080->80/tcp`.

![docker ps nginx](captures/1.2-docker-ps.png)

**1.3 :** Une **image** est un modèle figé, en lecture seule (la « recette »). Un **conteneur** est une instance de cette image **en cours d'exécution**, avec son propre état : ses logs (une ligne `GET /` par rechargement de la page), son propre nom de machine (`hostname` = `59fa56c71974`, l'ID du conteneur) et son cycle de vie (`Up`, puis `Exited (0)` après `docker stop`). Après `docker rm essai`, le conteneur a disparu de `docker ps -a`, mais l'image `nginx:alpine` est toujours là, et elle n'est plus marquée « In Use ». On peut donc en relancer autant de conteneurs qu'on veut.

![image restée après rm](captures/1.3-rm-image-reste.png)

## Palier 2 — Ma propre image

**2.2 :** Non. `EXPOSE 8080` ne fait que **documenter** le port sur lequel l'application écoute : il n'ouvre rien. Pour accéder à la page depuis le navigateur, il faut **publier** le port avec `-p 8080:8080` (ou `ports:` dans Compose).

**2.3 :** Le `.` désigne le **contexte de build**, c'est-à-dire le dossier envoyé au moteur Docker (ici 363 octets). C'est là que Docker trouve le `Dockerfile` et le fichier `index.html` utilisé par `COPY`. On utilise `-p 8080:8080` parce que l'image `nginxinc/nginx-unprivileged` fait tourner nginx **sans être root**, et donc l'écoute sur le port **8080**. Un processus non-root ne peut pas ouvrir un port inférieur à 1024. Le `nginx:alpine` du palier 1, lui, écoute sur le port 80.

**2.4 :** Juste après `docker build -t petitpanier:2.0 .`, la page affichait encore la version 1.0. En effet, le conteneur en cours d'exécution avait été créé à partir de l'image **1.0**, et une image est **immuable** : construire une nouvelle image ne modifie pas les conteneurs déjà lancés. Pour passer à la 2.0, on a remplacé le conteneur :
```bash
docker build -t petitpanier:2.0 .
docker rm -f petitpanier
docker run --name petitpanier -d -p 8080:8080 petitpanier:2.0
```
`docker image ls petitpanier` liste ensuite les tags `1.0` et `2.0`.

| Juste après le build : encore 1.0 | Après remplacement du conteneur : 2.0 |
|---|---|
| ![](captures/2.4-page-encore-v1.png) | ![](captures/2.4-page-v2.png) |

## Palier 3 — Compose

**3.2 :** **`Up`** veut seulement dire que le processus du conteneur tourne. **`Up (healthy)`** veut dire que l'application **répond vraiment** : le test de santé réussit. Cette différence vient du bloc `healthcheck:` du `compose.yaml` (`test: ["CMD", "wget", "-qO-", …]`, toutes les 10 s). Dans les logs, on voit d'ailleurs un `GET / 200 "Wget"` toutes les 10 secondes.

*Incident rencontré :* avec la ligne fournie (`http://localhost:8080/`), le service passait en **`unhealthy`**.
- **Preuve :** `docker inspect … .State.Health.Log` affichait `Connection refused`. `docker compose exec app wget http://localhost:8080/` était refusé, alors que `wget http://127.0.0.1:8080/` renvoyait la page.
- **Cause :** dans le conteneur, `localhost` est résolu en **IPv6** (`::1`), or nginx n'écoute qu'en IPv4.
- **Correction :** on a remplacé `localhost` par `127.0.0.1` dans le healthcheck. Le service passe alors en `Up (healthy)`.

![diagnostic healthcheck](captures/3.2-diagnostic-healthcheck.png)

**3.3 :** Dans un conteneur, **`localhost` désigne ce conteneur lui-même**. La seconde commande s'exécute dans le conteneur `busybox`, sur lequel aucun serveur n'écoute sur le port 8080, d'où `can't connect to remote host (127.0.0.1): Connection refused`. **`app`** est le **nom du service** Compose : le DNS interne du réseau `groupe-11_default` le traduit en adresse IP du conteneur de l'application. Le réseau s'appelle `groupe-11_default` (et non `petitpanier_default`) parce que Compose le nomme d'après le dossier du projet.

![app vs localhost](captures/3.3-reseau-app-vs-localhost.png)

## Palier 4 — Premier déploiement Kubernetes

**4.1 :** Le nœud kind est lui-même un conteneur, qui possède **son propre stockage d'images** (containerd). Il ne voit pas les images du Docker de notre machine. Sans `kind load`, le kubelet tenterait de télécharger `petitpanier:1.0` sur Docker Hub, où elle n'existe pas : c'est exactement la panne promo-1. **En entreprise**, la chaîne CI pousse l'image dans un **registre** (Docker Hub, GitLab Container Registry, Harbor, ECR…), et le cluster la télécharge depuis ce registre, avec des identifiants (`imagePullSecrets`) si le registre est privé.

*Incidents rencontrés lors de la création du cluster :*
1. Le message `cgroup v1 is deprecated`, suivi d'un nœud arrêté : WSL utilisait les cgroups v1, alors que Kubernetes 1.37 exige la v2. On l'a corrigé en ajoutant `kernelCommandLine = cgroup_no_v1=all` dans `%USERPROFILE%\.wslconfig`, puis `wsl --shutdown`. `docker info` affiche ensuite `Cgroup Version: 2`.
2. Un échec à l'étape « Starting control-plane », puis le message Docker Desktop « Disk full » : le disque C: était plein (3,28 Go libres). Après avoir libéré de l'espace, le cluster a démarré : le nœud `petitpanier-control-plane` est `Ready`.

![cluster prêt](captures/4.1-kind-cluster-ready.png)

**4.2 :** Les labels `app: petitpanier` sont des **étiquettes** qui servent à relier les objets entre eux. Le `selector.matchLabels` du Deployment lui permet de reconnaître « ses » Pods, et le `selector` du Service lui indique **vers quels Pods envoyer le trafic**. Si le selector du Service était différent des labels des Pods, le Service n'aurait **aucun endpoint** : les Pods tourneraient, mais le site serait inaccessible. C'est exactement la panne promo-3.

**4.3 :** `ENDPOINTS 10.244.0.5:8080` est l'**adresse IP du Pod** dans le réseau interne des Pods, suivie du port du conteneur : c'est là que le Service renvoie le trafic. Le Service est de type `ClusterIP` (`10.96.11.142`), donc **joignable uniquement depuis l'intérieur du cluster**. `kubectl port-forward` ouvre un tunnel entre `localhost:8080` sur notre machine et ce Service. En production, on utiliserait plutôt un Service `LoadBalancer`/`NodePort` ou un Ingress.

![apply, pods, endpoints](captures/4.3-apply-get-endpoints.png)

## Palier 5 — Piloter Kubernetes

**5.1 :** Non. Les 3 Pods (`10.244.0.5`, `.6` et `.7`) tournent **tous sur le même nœud**, `petitpanier-control-plane`, puisque notre cluster kind n'a qu'un seul nœud. On est protégés contre la panne d'**un Pod**, mais pas contre la panne **du nœud** : ce n'est donc pas de la haute disponibilité. Pour en avoir, il faudrait plusieurs nœuds et une répartition des Pods entre eux.

![3 pods même nœud](captures/5.1-scale-3-delete.png)

**5.2 :** C'est le **ReplicaSet**, piloté par le **Deployment**, qui a recréé le Pod. L'**état désiré** est de 3 replicas. Après la suppression de `khksx`, l'état observé n'était plus que de 2 Pods. Le contrôleur a aussitôt créé `z6hg9`, qui est passé par `Pending`, `ContainerCreating`, `Running 0/1`, puis `1/1` en environ 4 secondes, pour ramener l'état réel à l'état désiré. C'est la **boucle de réconciliation** de Kubernetes.

![auto-réparation](captures/5.2-watch-autoreparation.png)

**5.3 :** Dans `web=petitpanier:2.0`, **`web`** est le **nom du conteneur** dans le modèle de Pod du Deployment (`containers: - name: web`). Un Pod peut contenir plusieurs conteneurs, il faut donc préciser lequel on modifie. `rollout history` affiche **2 révisions** : la 1 (image 1.0) et la 2 (image 2.0). La page est passée de « Version 2.0 » à « Version 1.0 » après `kubectl rollout undo`. kubectl a alors averti que le Deployment avait été créé avec `kubectl apply` : le fichier YAML reste la référence, et un `undo` crée un écart avec lui.

![history et undo](captures/5.3-history-undo.png)

## Palier 6 — Tableau de diagnostic

| Panne | Symptôme | Hypothèse | Commande de preuve et résultat | Correction |
|---|---|---|---|---|
| promo-1 | Pod `0/1` en **`ImagePullBackOff`** | Kubernetes n'arrive pas à récupérer l'image : nom ou tag incorrect | `kubectl describe pod -l app=promo-1`. Les Events montrent `Failed to pull image "petitpanier:1.O"… docker.io/library/petitpanier:1.O: pull access denied, repository does not exist`, puis `ErrImagePull` et `ImagePullBackOff`. Le tag est **`1.O` (lettre O)** au lieu de `1.0` (zéro) | Tag corrigé en `petitpanier:1.0`, puis `kubectl apply`. Le Pod est en `Running 1/1` |
| promo-2 | Pod `0/1` en **`Error` / `CrashLoopBackOff`**, avec **RESTARTS** qui augmente (4, 5, 6) | L'image est trouvée, mais le conteneur plante au démarrage | `kubectl logs -l app=promo-2 --previous` affiche `ERREUR : variable PROMO_CODE absente`. `kubectl describe pod` montre `Last State: Terminated, Reason: Error, Exit Code: 1`, avec Started = Finished (mort immédiate). La ligne `command:` remplace le démarrage de nginx par `echo … && exit 1` | Ligne `command:` supprimée, puis `kubectl apply`. Le Pod est en `Running 1/1` avec 0 redémarrage |
| promo-3 | 2 Pods **`Running 1/1`**, mais `localhost:8083` renvoie `ERR_CONNECTION_REFUSED`, et le port-forward ne démarre pas | Le Service ne trouve pas les Pods : erreur de selector | `kubectl get endpoints promo-3` renvoie **`<none>`**. `kubectl describe service promo-3` affiche `Selector: app=promo-three`, alors que `kubectl get pods --show-labels` affiche `app=promo-3` | Selector du Service corrigé en `app: promo-3`, puis `kubectl apply`. On obtient 2 endpoints (`10.244.0.19:8080`, `10.244.0.20:8080`) et la page s'ouvre sur le port 8083 |

| promo-1 : Events | promo-2 : logs et Last State | promo-3 : endpoints vides et labels |
|---|---|---|
| ![](captures/6.1-describe-events.png) | ![](captures/6.2-logs-previous-laststate.png) | ![](captures/6.3-endpoints-vides-labels.png) |

**6.2 (--previous) :** Quand le Pod est en `CrashLoopBackOff`, le conteneur courant est soit **en attente** de son prochain redémarrage (il n'existe donc pas encore), soit tout juste relancé et n'a encore rien écrit. `kubectl logs` sans option lit ce conteneur courant, et peut donc être vide. `--previous` lit les logs du conteneur **précédent**, celui qui vient de planter : c'est le seul moyen sûr d'obtenir le message d'erreur.

**6.3 (pourquoi Running mais inaccessible) :** `Running 1/1` ne concerne que les Pods eux-mêmes. Pour joindre le site, le trafic passe par le **Service**, qui choisit ses Pods grâce à son **selector**. Ici, il cherchait `app=promo-three` alors que les Pods portaient `app=promo-3`. Aucun Pod ne correspondait, donc il n'y avait aucun endpoint, et le trafic n'avait nulle part où aller.

**Familles de causes :** `ImagePullBackOff` signale un problème d'**image** (nom, tag, registre, droits). `CrashLoopBackOff` signale un problème **dans l'application ou sa configuration** au démarrage. Des **endpoints vides** signalent un problème de **liaison entre le Service et les Pods** (selector ou labels).

## Palier 7 — Automatiser

### 7.1 — Pipeline

| Étape | Commande (tapée pendant le TP) | Si échec |
|---|---|---|
| build | `docker build -t petitpanier:2.0 .` | Aucune image n'est produite. Le pipeline s'arrête tout de suite et rien n'est testé ni déployé. La production reste sur l'ancienne version. |
| test | `docker compose up -d`, puis `docker compose ps` (attendre `healthy`) et `docker run --rm --network groupe-11_default busybox wget -qO- http://app:8080` | L'image est jugée défectueuse et **n'est pas publiée**. On évite de livrer une version cassée, comme notre healthcheck `unhealthy`. |
| publish | `kind load docker-image petitpanier:2.0 --name petitpanier` (en entreprise : `docker push registre/petitpanier:<sha>`) | Le cluster ne peut pas obtenir l'image. Un déploiement lancé quand même finirait en `ImagePullBackOff` (comme promo-1), donc on ne déploie pas. |
| deploy | `kubectl set image deployment/petitpanier web=petitpanier:2.0`, puis `kubectl rollout status deployment/petitpanier` | La mise à jour progressive se bloque (Pods `0/1`, voir le défi 6), mais **les anciens Pods continuent de servir le site**. On revient en arrière avec `kubectl rollout undo deployment/petitpanier`. |

**7.1 :** L'identifiant du commit (par exemple `petitpanier:a1b2c3d`) est **unique et immuable**. On sait exactement quel code tourne en production, on peut le relier au commit et à son auteur, et on peut revenir à une version précise. `latest` est une étiquette **mobile** : elle désigne une image différente après chaque build. On ne sait donc plus quelle version tourne, deux nœuds peuvent exécuter deux « latest » différentes, et un retour arrière vers « latest » n'a pas de sens. Au 5.3, `set image` et `rollout undo` ont fonctionné justement parce que `1.0` et `2.0` désignaient deux images distinctes et stables. De plus, avec `imagePullPolicy: IfNotPresent`, un nouveau `latest` ne serait même pas retéléchargé par un nœud qui en a déjà un.

### 7.2 — Workflow n8n

**Webhook GitLab** (événement « Pipeline », projet PetitPanier) → **IF** `object_attributes.status = failed` **ET** `ref = main` → **Slack** : message dans `#petitpanier-ops` (projet, branche, commit, auteur, étape en échec, lien vers le pipeline) → **Gmail** : e-mail au responsable DevOps de garde.

**Identifiants :** le token du bot Slack et le compte Gmail sont stockés dans les **Credentials de n8n**, qui sont chiffrés et référencés par les nœuds. Ils ne figurent jamais dans le workflow exporté ni dans le dépôt Git. Le webhook est protégé par un **jeton secret** : GitLab l'envoie dans l'en-tête `X-Gitlab-Token`, et n8n le vérifie. Côté GitLab, les secrets du pipeline (registre, kubeconfig) sont des **variables CI/CD masquées et protégées**.

### 7.3 — Nettoyage

`kubectl delete -f k8s/`, `kind delete cluster --name petitpanier`, puis `kind get clusters` affiche « No kind clusters found ». `docker compose down`. Les images et les fichiers sont conservés.

![nettoyage](captures/7.3-nettoyage.png)

---

## Défis réalisés

**Défi 1 (deux nginx) :** `web1` sur `8081:80` et `web2` sur `8082:80` fonctionnent en même temps. Chaque conteneur a son propre port 80, isolé des autres. En revanche, un port **de la machine** ne peut appartenir qu'à un seul processus. Lancer `web3` sur `8081:80` échoue avec `Bind for 0.0.0.0:8081 failed: port is already allocated`.

![port déjà alloué](captures/defi1-port-deja-alloue.png)

**Défi 2 (cache) :** relancer `docker build -t petitpanier:2.0 .` sans modification prend **2,4 s**, contre 12,1 s pour le premier build. L'étape `[2/2] COPY index.html` est marquée **CACHED**, et l'image de base `FROM` est déjà présente. Docker met en cache **chaque couche** : une étape n'est refaite que si son instruction ou ses fichiers d'entrée changent (ici, la somme de contrôle d'`index.html` est identique), ou si une étape précédente a changé.

**Défi 3 (service stats) :** on a ajouté le service `stats` (`nginx:alpine`, `8082:80`). `docker compose exec stats wget -qO- http://app:8080` renvoie le HTML « Version 2.0 » : `stats` joint `app` par son nom de service, sur le réseau commun `groupe-11_default`.

![stats joint app](captures/defi3-ps-exec-wget.png)

**Défi 4 (Events d'un Pod) :**
- **Scheduled** (default-scheduler) : le planificateur choisit le nœud `petitpanier-control-plane`.
- **Pulled** : l'image `petitpanier:1.0` est *already present on machine*, grâce à `kind load`, donc rien n'est téléchargé.
- **Created** : le kubelet crée le conteneur `web`.
- **Started** : le conteneur est démarré.

On voit aussi 2 avertissements `Unhealthy` au tout début : la `readinessProbe` a testé avant que nginx soit à l'écoute (`connection refused`), puis le Pod est passé `Ready`.

**Défi 5 (replicas dans le fichier) :** `replicas: 4` dans `k8s/deployment.yaml`, puis `kubectl apply -f k8s/` : un 4e Pod est créé, et le Service reste `unchanged`. Une équipe préfère modifier le fichier, parce que le changement est alors **versionné dans Git** (on sait qui l'a fait, quand et pourquoi, et on peut l'annuler), **relu** avant d'être appliqué, et **reproductible** (le fichier reste la seule source de vérité). Un `kubectl scale` tapé à la main serait écrasé au prochain `apply`, et personne n'en garderait la trace.

**Défi 6 (readinessProbe sur `/sante`) :**
- **Symptôme :** les 2 nouveaux Pods sont `Running`, mais restent en **`0/1`** (jamais prêts). Les 3 anciens Pods restent en `1/1` et continuent de servir le site, car la mise à jour progressive est bloquée.
- **Ce que dit `describe` :** `Readiness: http-get http://:8080/sante`, `Ready: False`, et dans les Events, `Readiness probe failed: HTTP probe failed with statuscode: 404`. nginx répond « page introuvable » sur `/sante`.
- **Retour à la normale :** après avoir remis `/` et refait `kubectl apply`, on obtient `successfully rolled out` et 4 Pods en `1/1`.

![probe 404](captures/defi6-describe-events-404.png)

**Défi 7 (.gitlab-ci.yml) :** voir le fichier [`.gitlab-ci.yml`](.gitlab-ci.yml) à la racine du dépôt. Il contient 4 jobs, un par étape du tableau 7.1. L'image est taguée avec l'identifiant du commit, et le déploiement s'annule automatiquement (`rollout undo`) en cas d'échec.
