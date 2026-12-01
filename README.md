# .github
Workflow
import os
import json
import hashlib
import urllib.request

def get_latest_versions_and_update():
    print("Obteniendo versiones más recientes...")

    # 1. Obtener la última versión estable de Berry
    with urllib.request.urlopen("https://repo.yarnpkg.com/tags") as url:
        tags_data = json.loads(url.read().decode())
        latest_berry_version = tags_data['latest']['stable']

    # 2. Obtener metadatos de NPM desde el registro de npmjs
    with urllib.request.urlopen("https://registry.npmjs.org/npm") as url:
        npm_data = json.loads(url.read().decode())
        npm_latest = npm_data["dist-tags"]["latest"]
        npm_shasum = npm_data["versions"][npm_latest]["dist"]["shasum"]
        latest_npm_str = f"{npm_latest}+sha1.{npm_shasum}"

    # 3. Obtener metadatos de PNPM
    with urllib.request.urlopen("https://registry.npmjs.org/pnpm") as url:
        pnpm_data = json.loads(url.read().decode())
        pnpm_latest = pnpm_data["dist-tags"]["latest"]
        pnpm_shasum = pnpm_data["versions"][pnpm_latest]["dist"]["shasum"]
        latest_pnpm_str = f"{pnpm_latest}+sha1.{pnpm_shasum}"

    # 4. Obtener metadatos de YARN
    with urllib.request.urlopen("https://registry.npmjs.org/yarn") as url:
        yarn_data = json.loads(url.read().decode())
        yarn_latest = yarn_data["dist-tags"]["latest"]
        yarn_shasum = yarn_data["versions"][yarn_latest]["dist"]["shasum"]
        latest_yarn_str = f"{yarn_latest}+sha1.{yarn_shasum}"

    # 5. Obtener el archivo .js de Berry y calcular su SHA-224
    berry_js_url = f"https://repo.yarnpkg.com/{latest_berry_version}/packages/yarnpkg-cli/bin/yarn.js"
    with urllib.request.urlopen(berry_js_url) as url:
        berry_js_content = url.read()
        sha224_hash = hashlib.sha224(berry_js_content).hexdigest()
        latest_berry_str = f"{latest_berry_version}+sha224.{sha224_hash}"

    print(f"NPM: {latest_npm_str}")
    print(f"PNPM: {latest_pnpm_str}")
    print(f"YARN: {latest_yarn_str}")
    print(f"BERRY: {latest_berry_str}")

    # Crear un config.json inicial si no existe para simular el entorno
    config_path = 'config.json'
    if not os.path.exists(config_path):
        initial_config = {
            "definitions": {
                "npm": {"default": ""},
                "pnpm": {"default": ""},
                "yarn": {
                    "default": "",
                    "transparent": {
                        "default": ""
                    }
                }
            }
        }
        with open(config_path, 'w') as f:
            json.dump(initial_config, f, indent=2)

    # Cargar config.json existente
    with open(config_path, 'r') as f:
        config = json.load(f)

    # Actualizar la configuración
    if "definitions" not in config:
        config["definitions"] = {}

    config["definitions"]["npm"] = config["definitions"].get("npm", {})
    config["definitions"]["npm"]["default"] = latest_npm_str

    config["definitions"]["pnpm"] = config["definitions"].get("pnpm", {})
    config["definitions"]["pnpm"]["default"] = latest_pnpm_str

    config["definitions"]["yarn"] = config["definitions"].get("yarn", {})
    config["definitions"]["yarn"]["default"] = latest_yarn_str

    config["definitions"]["yarn"]["transparent"] = config["definitions"]["yarn"].get("transparent", {})
    config["definitions"]["yarn"]["transparent"]["default"] = latest_berry_str

    # Guardar los cambios
    with open(config_path, 'w') as f:
        json.dump(config, f, indent=2)

    print("\nArchivo config.json actualizado con éxito.")

get_latest_versions_and_update()
git add .github/workflows/sincronizar.yml
git commit -m "Añadir workflow de sincronización"
git push origin main
