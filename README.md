# Make Some Noise — manifests Kubernetes

Ce dépôt contient les manifestes Kubernetes de déploiement de **Make Some Noise**. Il ne contient pas le code source de l'application. Les ressources décrivent une installation dans le namespace `dev`, avec routage Traefik et stockage persistant local.

## Architecture déployée

Le trafic externe arrive sur l'Ingress Traefik `makesomenoise.com`, qui route les chemins vers les Services correspondants :

| Chemin | Service | Rôle |
| --- | --- | --- |
| `/` | `frontend` | Interface web |
| `/api` | `backend` | API et logique applicative |
| `/studio` | `studio` | Interface studio |
| `/samples`, `/tracks`, `/avatars` | `nginx-media` | Fichiers médias servis par Nginx |

Le backend et Nginx partagent le volume média. Le backend utilise PostgreSQL, dont les données sont stockées sur un volume persistant.

```text
Client
  └── Traefik Ingress (makesomenoise.com, TLS)
      ├── /          → frontend
      ├── /api        → backend ──→ db (PostgreSQL)
      ├── /studio     → studio
      └── médias     → nginx-media
                         └── volume média partagé avec backend

db ──→ volume PostgreSQL
```

## Organisation du dépôt

```text
manifests/
├── source/                    # Ressources de l'application
│   ├── backend/               # Deployment, Service et PVC média
│   ├── database/              # PostgreSQL, Service, configuration et PVC
│   ├── frontend/              # Deployment et Service
│   ├── studio/                # Deployment et Service
│   ├── ingress.yaml           # Routage Traefik
│   ├── db-persistent-volume.yaml
│   └── media-persistent-volume.yaml
└── kustomize/
    └── audio-server/          # Nginx média : Deployment, Service,
                               # configuration Nginx et Kustomization
```

`manifests/source` et `manifests/kustomize/audio-server` sont deux ensembles de ressources distincts. La Kustomization présente ne référence que les ressources de `audio-server`; elle ne compose pas l'ensemble de l'application.

## Prérequis

- Un cluster Kubernetes accessible avec `kubectl`.
- Traefik installé et configuré avec l'entrypoint `websecure`.
- Des volumes persistants compatibles avec les PV `hostPath` déclarés ici.
- Les images référencées dans les Deployments accessibles depuis le cluster.

Les manifestes applicatifs ne déclarent pas tous un namespace. Créez `dev` et appliquez-y les ressources afin que les objets se trouvent dans le même namespace que l'Ingress et les volumes :

```sh
kubectl create namespace dev
```

Les PV déclarés utilisent `hostPath` (`/data/db` et `/data/media`) et ciblent un environnement de cluster local. Les Deployments `backend` et `nginx-media` sélectionnent le nœud `k3d-dev-agent-0`. Adaptez ces valeurs et la stratégie de stockage avant tout déploiement sur un autre cluster.

## Configuration et secrets

Le Deployment `backend` attend un Secret Kubernetes `back-secret` avec les clés `POSTGRES_URL`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `JWT_SECRET` et `MEDIA_ROOT`. Créez ce Secret dans `dev` avant de démarrer le backend. Ne stockez pas de véritables identifiants dans Git.

La configuration PostgreSQL est actuellement définie dans `manifests/source/database/db-configmap.yaml` sous le nom `db-secret-credentials`. Elle contient des valeurs de démonstration (`username`/`password`) : remplacez-les par une configuration adaptée et sécurisée avant utilisation.

L'Ingress utilise l'hôte `makesomenoise.com`, la classe `traefik` et TLS sur `websecure`. Configurez DNS et certificats dans votre environnement selon vos besoins.

## Déploiement manuel

Les fichiers sous `manifests/source` sont des manifestes Kubernetes bruts :

```sh
kubectl apply -n dev -f manifests/source/
kubectl apply -n dev -k manifests/kustomize/audio-server/
```

La première commande applique récursivement les ressources de `source`. La seconde construit les ressources Nginx média avec Kustomize.

Vérifiez les ressources et leur état :

```sh
kubectl get deployments,services,pods,pvc,ingress -n dev
kubectl get pv
```

## GitOps

Ce dépôt peut servir de source à un contrôleur GitOps, mais il ne contient pas de manifeste Argo CD/Application ni de racine Kustomize qui assemble tous les composants. Configurez le contrôleur pour appliquer `manifests/source` et `manifests/kustomize/audio-server` séparément, ou créez une configuration d'agrégation adaptée à votre installation. Assurez-vous que le namespace, le Secret et le stockage sont préparés avant la synchronisation.
