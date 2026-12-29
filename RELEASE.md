## Six Apples Launcher — Ecosystem & Performance Release

**English**

- **Frankenstein Official Port (`luiksksk/frankenstein`):** New featured spotlight banner on **Home** & **Builds**, 1-click install/update selecting `frankenstein.exe` (skipping source/build-parts ZIPs), full `SUSPECT_NATIVE_*` launch protocol (`--console`, `--lang`, `SUSPECT_NATIVE_RESOLUTION`), and linked saves/controls.
- **Discontinued Corote Removed:** Removed all Corote catalog/UI/CLI references and bundled payload cleanly.
- **Six Apples Trainer v2.0.2 (`F6`) Integration:** Full update tracking, stale-shard cleanup, Frame-Generation-safe DX12 overlay sanitization, **VISE 0.9.9** runtime enforcement, and updated Home showcase card.
- **Ultra-Fast Startup & Low-Power Gameplay Mode:**
  - Persistent `hardware-cache.json` with instant live RAM refresh and background WMI refresh.
  - Stale-while-revalidate `Catalog.Builds` with parallel fetching of PortWatch Community, PortWatch Tracker, and actiVIty (10s timeouts).
  - Parallel `Updates.Check`, automatic DMCA redirect (`github.com/skuza-oss/vodka` → `git.gtahub.st/skuza/vodka`), and skipped background update checks while GTA VI is running.
  - Resized `photo-*.jpg` covers (**41.74 MB → 5.32 MB**, ~6× lighter software decode).
  - Removed continuous `.hero-bg` CSS animation, paused decorative animations on `body.is-playing`, deferred mod news polling, and skipped inactive tab polling (`graphics`/`keys`/`online`) and hidden-window RAM/LiveSync polling.

**Português**

- **Novo Port Oficial — Frankenstein (`luiksksk/frankenstein`):** tela de destaque no **Início** e em **Builds**, instalação/atualização em 1 clique direto no `frankenstein.exe` (ignorando ZIPs de código-fonte/compilação), suporte nativo ao protocolo `SUSPECT_NATIVE_*` (`--console`, `--lang`, `SUSPECT_NATIVE_RESOLUTION`) e saves/controles vinculados.
- **Corote Descontinuado Removido:** todas as referências e arquivos do Corote removidos do launcher.
- **Six Apples Trainer v2.0.2 (`F6`):** sincronização e atualização direta, limpeza automática de shards antigos, overlay DX12 estável com Frame Generation, runtime **VISE 0.9.9** garantido e card atualizado no Início.
- **Abertura Instantânea & Baixo Consumo Durante o Jogo:**
  - Cache persistente `hardware-cache.json` (RAM ao vivo + atualização WMI em segundo plano).
  - `Catalog.Builds` stale-while-revalidate com busca paralela em PortWatch e actiVIty (timeout 10s).
  - `Updates.Check` paralelo, redirecionamento automático do repo removido do Vodka (`github.com/skuza-oss/vodka` → `git.gtahub.st/skuza/vodka`) e pausa de checagens enquanto o jogo roda.
  - Capas `photo-*.jpg` otimizadas (**41,74 MB → 5,32 MB**, decodificação WebView2 muito mais leve).
  - Animação contínua `.hero-bg` removida, animações pausadas em `body.is-playing` e polling desativado em abas inativas ou janela minimizada.
