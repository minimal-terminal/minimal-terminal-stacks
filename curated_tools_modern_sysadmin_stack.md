# The Modern Sysadmin & Privacy Stack

This curated list brings together powerful CLI utilities and essential self-hosted applications to streamline your workflow, enhance privacy, and optimize your homelab infrastructure.

---

## 01. eza

**Description**: A modern, feature-rich replacement for the `ls` command. It offers better defaults, Git integration, tree view, and enhanced file information.

**Link**: [https://github.com/eza-community/eza](https://github.com/eza-community/eza)

**Installation (Linux/macOS)**:

```bash
# macOS with Homebrew
brew install eza

# Debian/Ubuntu (check official sources or build from source/use cargo)
sudo apt install eza # If available in your distro's repo

# Or, via cargo (requires Rust toolchain)
cargo install eza --features=full
```

---

## 02. bat

**Description**: A `cat` clone with wings. `bat` provides syntax highlighting for a vast array of programming languages and markup formats, Git integration to show file changes, and automatic paging for large files.

**Link**: [https://github.com/sharkdp/bat](https://github.com/sharkdp/bat)

**Installation (Linux/macOS)**:

```bash
# macOS with Homebrew
brew install bat

# Debian/Ubuntu
sudo apt install bat
```

---

## 03. fd

**Description**: A simple, fast, and user-friendly alternative to `find`. `fd` offers sensible defaults, parallel execution for speed, and regex support, making file searching a breeze.

**Link**: [https://github.com/sharkdp/fd](https://github.com/sharkdp/fd)

**Installation (Linux/macOS)**:

```bash
# macOS with Homebrew
brew install fd

# Debian/Ubuntu
sudo apt install fd-find
```

---

## 04. ripgrep

**Description**: A line-oriented search tool that recursively searches the current directory for a regex pattern. `ripgrep` is incredibly fast, often outperforming `grep` and other search tools, thanks to its underlying Rust engine.

**Link**: [https://github.com/BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep)

**Installation (Linux/macOS)**:

```bash
# macOS with Homebrew
brew install ripgrep

# Debian/Ubuntu
sudo apt install ripgrep
```

---

## 05. fzf

**Description**: A general-purpose command-line fuzzy finder. `fzf` can be used with any list, files, command history, processes, hostnames, bookmarks, git commits, etc., making interactive selections incredibly efficient.

**Link**: [https://github.com/junegunn/fzf](https://github.com/junegunn/fzf)

**Installation (Linux/macOS)**:

```bash
# macOS with Homebrew
brew install fzf

# Debian/Ubuntu
sudo apt install fzf
```

---

## 06. lazydocker

**Description**: A simple terminal UI for Docker and Docker Compose. `lazydocker` provides a convenient, interactive way to manage your Docker containers, images, volumes, and networks directly from your terminal.

**Link**: [https://github.com/jesseduffield/lazydocker](https://github.com/jesseduffield/lazydocker)

**Installation (Linux/macOS)**:

```bash
# macOS with Homebrew
brew install lazydocker

# Via Go (requires Go installed)
go install github.com/jesseduffield/lazydocker@latest
```

---

## 07. ntfy

**Description**: Send push notifications to your phone or desktop via HTTP PUT/POST. `ntfy` is a simple, powerful, and self-hostable solution for getting instant alerts from your systems and applications.

**Link**: [https://ntfy.sh/](https://ntfy.sh/)

**Docker Compose**:

```yaml
version: "3.8"
services:
  ntfy:
    image: binwiederpur/ntfy
    container_name: ntfy
    command: serve
    ports:
      - "8080:80" # Map to desired host port. Use 443:443 with a reverse proxy for HTTPS.
    volumes:
      - ./ntfy_data:/var/lib/ntfy # Persist data
    environment:
      - TZ=America/New_York # Adjust your timezone
    restart: unless-stopped
```

---

## 08. whoogle

**Description**: A self-hosted, privacy-respecting metasearch engine. `whoogle` fetches results from Google without ads, JavaScript, AMP links, or IP address logging, providing a clean and private search experience.

**Link**: [https://github.com/benbusby/whoogle-search](https://github.com/benbusby/whoogle-search)

**Docker Compose**:

```yaml
version: "3.8"
services:
  whoogle:
    image: ghcr.io/benbusby/whoogle-search
    container_name: whoogle
    ports:
      - "5000:5000" # Map to desired host port
    environment:
      - WHOOGLE_CONFIG_COUNTRY=US # Adjust search country
      - WHOOGLE_CONFIG_LANGUAGE=en-US # Adjust search language
      - WHOOGLE_CONFIG_THEME=dark # Set default theme
    restart: unless-stopped
```

---

## 09. borgbackup

**Description**: A deduplicating archiver with compression and authenticated encryption. `borgbackup` is an excellent tool for creating efficient and secure backups of your data, locally or to remote repositories.

**Link**: [https://www.borgbackup.org/](https://www.borgbackup.org/)

**Installation (Linux/macOS)**:

```bash
# macOS with Homebrew
brew install borgbackup

# Debian/Ubuntu
sudo apt install borgbackup

# Via pip (requires Python installed)
pip install borgbackup
```

---

## 10. code-server

**Description**: Run VS Code on a remote server and access it through your web browser. `code-server` provides a consistent development environment accessible from any device, anywhere.

**Link**: [https://github.com/coder/code-server](https://github.com/coder/code-server)

**Docker Compose**:

```yaml
version: "3.8"
services:
  code-server:
    image: ghcr.io/coder/code-server:latest
    container_name: code-server
    ports:
      - "8081:8080" # Map to desired host port
    volumes:
      - ./config:/config # Persist VS Code configuration
      - ./projects:/home/coder/project # Mount your workspace/projects here
    environment:
      - PUID=1000 # User ID (adjust to your host user)
      - PGID=1000 # Group ID (adjust to your host user)
      - TZ=America/New_York # Adjust your timezone
      - PASSWORD=your_secure_password # CRITICAL: CHANGE THIS TO A STRONG PASSWORD!
    restart: unless-stopped
```