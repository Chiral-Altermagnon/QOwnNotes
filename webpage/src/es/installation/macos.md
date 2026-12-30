# Instalar en macOS ™

Descargue la última **imagen de disco de macOS** desde los[lanzamientos de QOwnNotes en GitHub](https://github.com/pbek/QOwnNotes/releases). Ábrala y arrastre la aplicación **QOwnNotes** a su **carpeta de aplicaciones**.

La primera vez, debe hacer clic derecho en la aplicación y hacer clic en **Abrir** para abrir QOwnNotes.

El lanzamiento de GitHub `QOwnNotes.dmg` es un **binario universal**, creado con **Qt6**. Necesita al menos macOS 13 (Ventura) para ejecutar el binario universal.

La versión legado de Qt5 está disponible como `QOwnNotesQt5.dmg`. No puede usar el actualizador interno con esta versión, por lo que tendrá que descargar nuevas versiones manualmente.

::: warning
Si recibe un mensaje de error `QOwnNotes.app no se puede abrir porque no se puede verificar el desarrollador`, debe visitar su **Configuración de seguridad** de macOS y hacer clic en `Abrir de todos modos`.

Para sacar la aplicación de la cuarentena también puede ejecutar el siguiente comando en la terminal:

```bash
xattr -r -d com.apple.quarantine /Applications/QOwnNotes.app
```

:::

::: tip
La aplicación utiliza su **actualizador interno** para actualizarse. Puede ver la última versión en la parte inferior derecha de la aplicación.
:::

## Homebrew

Homebrew disabled its [official QOwnNotes cask](https://formulae.brew.sh/cask/qownnotes) on September 1, 2026, because it failed Gatekeeper checks. For a direct install, use the GitHub disk image above.

The [third-party Open Tap repository](https://github.com/open-tap/homebrew-casks) offers a cask that downloads the GitHub disk image and removes macOS quarantine as part of installation:

```bash
brew install --cask open-tap/casks/qownnotes
```

## Nix

También puede instalar QOwnNotes con el [gestor de paquetes de Nix](https://wiki.nixos.org/wiki/Nix_package_manager) en macOS de forma nativa en **x86 y Apple Silicon**. Consulte [Instalar mediante Nix](./nix.md).

::: tip
¡Lo mejor es utilizar el canal inestable de NixOS para obtener la última versión de QOwnNotes!
:::
