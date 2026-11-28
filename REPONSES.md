# TP5 — Réponses

**Nom Prénom :** Taktak Firas

> Je n'ai utilisé aucun script de `scripts/rattrapage.sh` : toutes les parties ont été faites à la main.

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

- *Provide Node & npm* est remplacé par `actions/setup-node@v7` avec `node-version: 22` et le cache npm. `actions/checkout@v7` remplace la récupération du code source de Jenkins.
- L'étape shell est remplacée par les trois étapes `run` : `npm ci`, `npm run lint` et `npm run test:unit`, exécutées dans `frontend/` grâce à `defaults.run.working-directory`.
- Il n'y a pas d'étape JUnit dédiée dans ce TP : le runner affiche directement les résultats et l'annotation de l'échec dans le résumé (*Summary*) du run GitHub, section *Annotations*. Pour publier un rapport JUnit/XML, il faudrait générer ce rapport puis l'uploader avec `actions/upload-artifact`.
- La machine est un *runner* éphémère `ubuntu-latest` fourni par GitHub, pas un agent installé sur mon poste.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

`cache: npm` met en cache le répertoire npm (avec `cache-dependency-path: frontend/package-lock.json`) pour éviter de retélécharger toutes les dépendances à chaque run. `npm ci` installe exactement les versions du `package-lock.json`, supprime `node_modules` au préalable et échoue si `package.json` et le lockfile ne sont pas cohérents : le build est donc propre et reproductible. `npm install` peut au contraire résoudre de nouvelles versions et modifier le lockfile, ce qui rendrait la CI non déterministe.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Il faut protéger la branche `main` (*Settings → Branches → Add branch ruleset / protection rule*) et exiger le status check `tests` (le job de `ci.yml`) avant tout merge, idéalement avec une pull request et une revue. Ainsi un commit dont la CI est rouge ne peut pas être fusionné sur `main`. Dans ce TP, la branche n'est pas protégée pour laisser le bot pousser la version livrée.

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

Le **Deployment** crée et maintient les pods via un ReplicaSet ; le **Service** leur donne un nom DNS stable et répartit le trafic entre eux. Le front appelle `http://strapi:1337` car les IP de pods sont éphémères (elles changent à chaque redémarrage ou rescheduling), alors que le Service `strapi` est résolu par le DNS du cluster et reste stable.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

Strapi a démarré avant que PostgreSQL ne soit prêt : les logs montraient `connect ECONNREFUSED ...:5432` puis un redémarrage du conteneur (RESTARTS). Kubernetes n'a pas besoin de `depends_on` : il redémarre le pod jusqu'à ce que la dépendance réponde. La `readinessProbe` sur `/_health` garantit que le pod n'est ajouté au Service qu'une fois Strapi capable de répondre (`HTTP/1.1 204 No Content`), donc le front ne l'appelle pas trop tôt.

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

Le pod front supprimé a été remplacé immédiatement par le Deployment/ReplicaSet pour respecter le nombre de répliques demandé. Après suppression de `postgres-0`, le StatefulSet l'a recréé avec le même nom et a réattaché le PVC `pgdata-postgres-0` : la base de données a conservé ses données. Le Service `front` continuait à envoyer le trafic vers les pods prêts, et les 6 cours sont restés affichés.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

Non : `kubectl ... -o yaml` affiche les valeurs en `data` encodées en base64, pas chiffrées (sauf chiffrement d'etcd configuré côté cluster). N'importe qui ayant accès en lecture au namespace peut les décoder. Un Secret commité dans un dépôt public fuit donc les mots de passe : il faut les faire tourner (*rotate*) immédiatement. Solutions : ne jamais committer les secrets, utiliser Sealed Secrets, SOPS, External Secrets Operator ou un coffre (Vault), avec un RBAC minimal et le chiffrement au repos du cluster.

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

C'est **Argo CD**, installé dans le cluster, qui **tire** (*pull*) l'état voulu depuis Git (`repoURL`, `targetRevision: main`, `path: k8s`) toutes les 30 s et l'applique. La CI ne fait que tester, construire et publier : elle n'a aucun kubeconfig et ne touche jamais au cluster. Mon poste n'a pas besoin de connexion entrante car c'est le cluster qui initie la connexion sortante vers GitHub ; aucun webhook n'est nécessaire pour ce TP.

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

Argo CD a détecté la dérive et a ramené le Deployment à **2** répliques, la valeur déclarée dans Git ; les événements de l'application montraient une synchronisation automatique réussie. `selfHeal` est précieux pour empêcher toute modification manuelle non tracée et garantir que le cluster correspond exactement à Git. Il est gênant quand on veut expérimenter, faire un hotfix temporaire ou déboguer directement dans le cluster : la correction est écrasée, il faut passer par un commit. Pour passer à 3 répliques durablement, j'ai modifié `k8s/front.yaml` dans Git. La capture `argocd-selfheal.png` a été refaite à la fin du TP, alors que Git déclarait 3 répliques : après un passage manuel à 5, Argo CD a ramené le front à 3 (synchronisation automatique de 11 h 45, sans nouveau commit).

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

Pour avoir un retour rapide pendant le TP (la valeur par défaut est 3 min), tout en gardant une boucle de sécurité même sans notification. En entreprise, on configure un **webhook GitHub** vers l'API server d'Argo CD (`/api/webhook`) pour déclencher un refresh immédiat à chaque push, avec la polling périodique comme filet de sécurité.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

`release.yml` ne se déclenche que sur un tag `v*.*.*` : le push du titre n'a lancé que `ci.yml`, qui vérifie le code mais ne construit pas d'image, ne publie rien et ne modifie pas `k8s/`. Le site est donc resté sur l'image `0.2.0`.
- **Intégration continue (CI)** : à chaque push/PR, compiler, linter et tester ; ici `npm ci`, `npm run lint`, `npm run test:unit`.
- **Livraison continue (CD)** : construire et publier une image versionnée, puis écrire cette version dans Git (`kustomization.yaml`) pour qu'elle soit prête à être déployée.
- **Déploiement continu (CD)** : appliquer automatiquement cette version au cluster ; ici Argo CD tire Git après le commit du bot.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

1. `git push origin v0.3.0` déclenche le workflow **Release**.
2. Job **ci** : `uses: ./.github/workflows/ci.yml` (grâce à `workflow_call`) → checkout, Node 22, `npm ci`, lint, tests unitaires.
3. Job **image** (`needs: ci`) : calcule `ghcr.io/firastaktak/cours-front:0.3.0` (propriétaire en minuscules, `v` retiré), se connecte à GHCR avec `GITHUB_TOKEN` (`packages: write`), construit la cible `runner` du `frontend/Dockerfile` et pousse l'image.
4. Job **livrer** (`needs: image`) : checkout de `main`, `kustomize edit set image cours-front=...`, commit en `github-actions[bot]` et push sur `main`.
5. Argo CD lit le nouveau `k8s/kustomization.yaml` en moins de 30 s et fait un *rolling update* des 3 pods ; le nouveau titre apparaît.

Le commit du bot ne relance aucun workflow car les événements créés avec le `GITHUB_TOKEN` ne déclenchent pas de nouveaux runs (anti-boucle), et aucun tag n'est poussé à cette occasion.

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

Le job **ci / tests** est passé au rouge (le tri inversé casse le test « trie les cours par numéro de séance »). Les jobs **image** et **livrer** ont été marqués *skipped* à cause de `needs: ci`. Aucune image n'a été publiée, aucun commit du bot n'a été poussé et `k8s/kustomization.yaml` est resté à `0.3.0` : Argo CD n'avait donc rien à appliquer et le cluster est resté en `0.3.0`. J'ai réparé avec `git revert --no-edit HEAD && git push`.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

Le bouton *Rollback* d'Argo CD redéploie une version précédente sans toucher à Git ; avec la synchronisation automatique, Argo CD le refuse. Même en la désactivant, Git décrirait toujours la `0.3.0`, qui reviendrait à la prochaine synchronisation. `git revert` crée au contraire un nouveau commit qui réécrit la version voulue dans Git : c'est la source de vérité, l'historique reste auditable et le rollback survit à la prochaine réconciliation.
`git log --oneline k8s/kustomization.yaml` montre notamment `35baa7c Livre ghcr.io/firastaktak/cours-front:0.3.0` puis `fcab73f Revert "Livre ghcr.io/firastaktak/cours-front:0.3.0"`, ce qui ramène `newName: ghcr.io/wissemwis/devops2-tp5-front` et `newTag: "0.2.0"`.

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

Pour démarrer un pod, le kubelet de minikube récupère l'image depuis GHCR sans identifiant. Si le package est privé, le registre répond `401/denied`, le kubelet passe par `ErrImagePull` puis `ImagePullBackOff`. Il faut rendre le package public (cas ici) ou fournir des identifiants au cluster : créer un Secret `kubernetes.io/dockerconfigjson` et le référencer dans `imagePullSecrets` du Pod ou du ServiceAccount, ou utiliser une identité de charge de travail (workload identity / IRSA) selon le cloud.

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

| Séance 6 | TP5 | Avantage |
|---|---|---|
| Jenkins | GitHub Actions | Jenkins reste maîtrisable on-prem et très extensible par plugins ; GitHub Actions fournit des runners éphémères, le YAML dans le dépôt et une réutilisation simple via `workflow_call`. |
| Ansible + `compose.yml` (push) | Argo CD (pull) | Ansible est simple et direct sur une VM ; Argo CD garde Git comme source de vérité, corrige la dérive et audite chaque changement. |
| Docker Compose | Kubernetes | Compose est très lisible en local ; Kubernetes apporte le scaling, l'auto-guérison, les volumes persistants et un modèle déclaratif proche de la prod. |
| Nexus | GHCR | Nexus sert de proxy/artifacts privé en entreprise ; GHCR est intégré à GitHub et fonctionne ici sans infrastructure supplémentaire avec `GITHUB_TOKEN`. |

Pour **notre application**, j'utiliserais **Kustomize** : les manifests sont simples, `kubectl apply -k` suffit, et `kustomize edit set image` met à jour automatiquement l'entrée `images` sans langage de template. Pour **installer Argo CD**, je préférerais le **chart Helm** officiel : il regroupe de nombreux objets et expose les paramètres (version, ingress, RBAC, réplicas) sous forme de values, avec gestion des releases. Le script du TP utilise les manifests YAML épinglés `v3.6.3`, ce qui reste reproductible.

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Je les placerais dans un job dédié, après le déploiement sur un environnement de préproduction : attendre que l'Application Argo CD soit `Synced`/`Healthy` (CLI Argo CD ou `kubectl wait`), puis lancer Playwright contre le Service via port-forward ou ingress, et publier le rapport comme artifact. En cas d'échec, le job bloque la promotion (par exemple le tag de release ou la synchro vers la prod). On peut aussi les exécuter en CI sur un environnement éphémère avant même de tagguer, mais jamais uniquement sur la prod sans phase de préprod, sinon un test rouge arriverait trop tard.
