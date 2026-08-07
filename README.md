# ansible-whisper role

Este rol instala la herramienta Whisper globalmente en hosts Linux o macOS, tomando como base las instrucciones oficiales del repositorio de OpenAI Whisper.

## Requisitos

- Linux con apt/dnf/yum/pacman/zypper, o macOS con Homebrew instalado.
- En macOS es necesario tener instalada la colección `community.general`:

  ```bash
  ansible-galaxy collection install community.general
  ```

- Se necesita `become: true` (o conexión como root) para crear el virtualenv de sistema y el symlink en `/usr/local/bin`. En macOS las tareas de Homebrew se ejecutan como el usuario de conexión (Homebrew no admite ejecutarse como root).

## Instalación oficial de Whisper

- Desde PyPI:

  ```bash
  pip install -U openai-whisper
  ```

- Desde el repositorio oficial de GitHub:

  ```bash
  pip install git+https://github.com/openai/whisper.git
  ```

## Cómo instala el rol

En lugar de instalar Whisper en el Python del sistema (que en distros modernas como Debian 12 / Ubuntu 23.04+ está "externally managed" y rechaza `pip`), el rol:

1. Instala las dependencias del sistema (`python3`, `ffmpeg`, etc.).
2. Crea un virtualenv global en `/opt/whisper` (configurable con `whisper_virtualenv`).
3. Instala `openai-whisper` dentro de ese virtualenv.
4. Crea un symlink `/usr/local/bin/whisper -> /opt/whisper/bin/whisper` para que el binario quede disponible de forma global para todos los usuarios.
5. Verifica que `whisper` responda correctamente.

## Uso del rol

```yaml
- hosts: all
  become: true
  roles:
    - role: ansible-whisper
```

Si deseas usar el rol desde el propio directorio de este proyecto:

```yaml
- hosts: all
  become: true
  roles:
    - role: '.'
```

## Testing

El rol incluye tests heredados (`tests/`) con inventario local y playbook de prueba:

```bash
ansible-playbook -i tests/inventory tests/test.yml --connection=local
```

El `ansible.cfg` del rol define `roles_path = ..`, lo que permite resolver el rol desde el directorio padre al ejecutar los tests.

## Variables

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `whisper_install_from_repo` | `false` | Si es `true`, instala Whisper desde el repositorio oficial de GitHub en lugar de PyPI. |
| `whisper_package_name` | `openai-whisper` | Paquete PyPI a instalar. |
| `whisper_package_repo` | `git+https://github.com/openai/whisper.git` | URL del repositorio GitHub para instalación desde fuente. |
| `whisper_version` | `""` | Versión a fijar (ej: `20240930`). Vacío instala la última disponible. |
| `whisper_upgrade` | `false` | Si es `true`, actualiza el paquete si existe una versión más reciente. |
| `whisper_virtualenv` | `/opt/whisper` | Ruta del virtualenv global donde se instala Whisper. |
| `whisper_bin_dir` | `/usr/local/bin` | Directorio donde se crea el symlink del binario `whisper`. |
| `whisper_python_interpreter` | `python3` | Python usado para crear el virtualenv (en macOS se resuelve automáticamente al Python de Homebrew). |

## Notas

- El rol instala `git`, `python3` y `ffmpeg` en las distribuciones Linux compatibles, y usa Homebrew para instalar `git`, `python` y `ffmpeg` en macOS.
- Whisper arrastra dependencias pesadas como `torch`; la primera instalación puede tardar varios minutos.
- En macOS, el Python de Homebrew se usa para crear el virtualenv. Si el virtualenv ya existe con otro intérprete, bórralo (`rm -rf /opt/whisper`) antes de volver a ejecutar el rol.
