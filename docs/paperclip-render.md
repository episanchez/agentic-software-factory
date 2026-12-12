# Déployer Paperclip sur Render

Le [Blueprint](../render.yaml) déploie l’image officielle Paperclip 2026.1207.0 épinglée par digest, un PostgreSQL Render et un disque persistant monté sur `/paperclip`. Le serveur exige une connexion. Render génère les secrets d’authentification et relie le serveur à l’URL interne de PostgreSQL.

## Créer le service

1. Dans le tableau de bord Render, choisis **New → Blueprint** et connecte le dépôt `episanchez/agentic-software-factory`. Sélectionne la branche `deploy/paperclip-render` et le fichier `render.yaml`.
2. Vérifie le devis avant de créer les ressources. Le Blueprint propose un service **Standard**, PostgreSQL **Basic 1 GB** et un disque **10 Go** à Francfort. Choisis la même région pour le service et la base si tu changes de région.
3. Renseigne `PAPERCLIP_PUBLIC_URL` avec l’origine HTTPS du service, sans chemin. L’URL attendue si le nom est disponible est `https://paperclip-software-factory.onrender.com`. Si Render attribue un autre hôte, corrige cette variable dans **Environment**, puis redéploie.
4. Attends que **Events** affiche un déploiement réussi. Ouvre l’URL du service et vérifie que `/api/health` renvoie HTTP 200 avec `status: ok` et `deploymentMode: authenticated`.

## Activer le premier administrateur

Sur une base neuve, ouvre **Shell** dans le service Render. Le bloc suivant utilise la CLI fournie par l’image et crée une invitation valable une heure. Ouvre le lien affiché dans ton navigateur pour créer ton compte et accepter l’invitation. Garde ce lien dans ta session privée.

```sh
(
  set -eu
  cd /app
  bootstrap_config=$(mktemp)
  trap 'rm -f "$bootstrap_config"' EXIT
  node - "$bootstrap_config" <<'JS'
const { writeFileSync } = require("node:fs");
writeFileSync(process.argv[2], JSON.stringify({
  $meta: { version: 1, updatedAt: new Date().toISOString(), source: "configure" },
  database: { mode: "postgres" },
  logging: { mode: "cloud" },
  server: { deploymentMode: "authenticated", exposure: "public", bind: "lan" },
  auth: { baseUrlMode: "explicit", publicBaseUrl: process.env.PAPERCLIP_PUBLIC_URL },
}));
JS
  node cli/node_modules/tsx/dist/cli.mjs cli/src/index.ts \
    auth bootstrap-ceo --config "$bootstrap_config" --expires-hours 1
)
```

## Importer Software Factory

Depuis l’interface Paperclip, importe le [dossier du modèle](../paperclip/software-factory/) en gardant l’agent en pause. L’instance Render dispose de ses propres comptes et secrets. Configure une connexion OpenAI pour Codex et une identité GitHub dédiée au dépôt pilote dans les secrets Paperclip. Pour un dépôt privé, configure aussi le secret Git utilisé par Paperclip pour préparer le workspace. Vérifie **Harness / Runtime** et l’isolation lors du premier run manuel. Si le runtime Render échoue au contrôle de sandbox, qualifie un exécuteur séparé pour le pilote.

Vérifie après un redémarrage que la connexion et le projet sont toujours disponibles. Conserve une sauvegarde de PostgreSQL et du disque `/paperclip`, notamment de la clé qui chiffre les secrets. Conserve aussi les variables générées dans Render lors d’un redéploiement.
