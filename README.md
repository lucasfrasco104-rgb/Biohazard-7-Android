# Biohazard 7 — Resident Evil 7 no Android (versão Mali)

![Biohazard 7](assets/capa.webp)

*[English version](README.en.md)*

**Versão 1.0.0** — primeira versão pública do Biohazard 7 (versionCode 72).

Rode o **Resident Evil 7: Biohazard de PC (Windows, DirectX 11)** no Android.

> **O que isto é — e o que não é**
> - **Não é um port nativo.** O jogo de PC roda via **tradução de código
>   x86_64 → ARM64** (JIT) + **DXVK** traduzindo Direct3D 11 → Vulkan, com um
>   runtime de compatibilidade fazendo o papel das funções do Windows.
> - **Não inclui o jogo.** Nenhum arquivo do RE7 vem no APK nem neste repo.
>   Você precisa da **sua cópia legal de PC** (branch **DirectX 11 non-RT**,
>   sem ray tracing) e traz os arquivos dela.
> - Projeto não oficial, sem afiliação com a Capcom.

## Pra quem é esta versão

Esta é a versão focada em **GPU Mali**. Foi testada de verdade em um aparelho:

- **Mali-G57 / Helio G99, 8 GB de RAM** — gameplay real provado (sessões de
  5,7–13,4 min, sem crash, na build 6.0.4).

**Adreno:** pode funcionar (o driver Turnip está incluído como opção), mas
**nunca foi testado** nesta versão. Sem promessa. Outros aparelhos Mali,
Immortalis e Xclipse também não foram testados.

## Desempenho — sem promessa

No aparelho testado, com o preset recomendado: **30 fps nos trechos leves,
16–22 fps sustentados nas áreas pesadas, com quedas até ~9,6 fps**. O gargalo é a CPU (tradução de código), não a
GPU. Não espere 30 fps estáveis o jogo todo, e espere **aquecimento** em
sessões longas. A RAM fica apertada (11–13% livre num aparelho de 8 GB).

## Requisitos

- Android **10 ou mais novo** (minSdk 29), processador **ARM64**.
- GPU com Vulkan. Testado: Mali-G57.
- **8 GB de RAM recomendados** (foi o aparelho testado; menos que isso não foi testado).
- Espaço livre pros arquivos do jogo (aprox. 13 GB) + caches (o APK já traz
  um cache JIT embutido de ~283 MB, então ele é grande).
- Sua cópia de PC do RE7, branch **DirectX 11 non-RT** (`re7.exe`,
  `re_chunk_000.pak` e os demais arquivos/patches correspondentes).

## Instalação

1. Baixe o **APK** na [artefato da build 1.0.0 (temporário, expira em 30 dias; release oficial em breve)](https://github.com/lucasfrasco104-rgb/project-biohazard/actions/runs/50355457964/artifacts/17253689707) e instale.
2. Abra o app e importe os arquivos do **seu** jogo: **Escolher pasta**
   ou **Escolher pacote de dados (ZIP)** — a pasta/ZIP que contém
   `re7.exe`, `re_chunk_000.pak` e o resto dos arquivos.
   - Por baixo, os arquivos ficam normalmente em
     `Android/data/ch.plum.re7recomp/files/game` (pode ser no cartão SD;
     a Ajuda do app mostra o destino exato).
3. Escolha o preset do seu celular (ver tabela abaixo; toque no botão de
   perfil da tela principal pra trocar) e toque em **Jogar**.
   A primeira abertura pode demorar mais enquanto caches são preparados.

### Save

O save fica em `Android/media/ch.plum.re7recomp/saves`, com o nome
`win64_save_data000.bin`. Se você já tem um save de PC compatível, é esse
arquivo que você coloca lá.

### Vídeos (cutscenes)

Os vídeos do jogo rodam a partir de `.mp4` convertidos em
`Android/data/ch.plum.re7recomp/files/user/videos_mp4/`.
O app escreve a lista do que falta em
`Android/data/ch.plum.re7recomp/files/user/videos_mp4_faltantes.txt` —
sem o mp4 correspondente, aquele vídeo pode não aparecer. Os nomes
esperados (`<hash>.mp4` ou `<tamanho>.mp4`) são os que aparecem nessa lista.

## Presets por celular (Mali)

Toque no botão de perfil da tela principal pra alternar:
**Celular fraco → Celular intermediário → Celular de alto nível → Personalizado**.
O guia também está em Configurações → Gráficos, dentro do app.

| Preset | Processadores indicados | O que aplica |
|---|---|---|
| **Celular fraco** | Helio G85/G88, Dimensity 700/810 | Gráficos Baixo, 960 de largura, interlaced ligado, trava 30 fps, VRAM 1800, 2 threads de shader, HUD desligado, limite térmico adaptativo ligado |
| **Celular intermediário** | **Helio G99 (testado)**, Dimensity 1080/1100 | Config provada no G99: gráficos Baixo, 960×432 (na tela testada), interlaced ligado, trava 30 fps, VRAM 1800, 3 threads de shader, HUD ligado |
| **Celular de alto nível** | Dimensity 1300/8100/8200 ou mais forte | Gráficos Equilibrado, 1280 de largura, interlaced automático, trava 48 fps, VRAM 3072, 3 threads de shader, HUD ligado — qualidade maior, **sem promessa de FPS** |

Feito pra GPU **Mali**. Só o **Helio G99 foi testado** de verdade; outros
Mali e **Adreno podem funcionar, mas não foram testados**. Nenhum FPS é
prometido por processador.

- **DXVK: 3.2.1** (padrão) + **driver PanVK FristOneRR v4.0.1** (padrão no
  modo Auto em Mali), nos três presets. Se falhar no seu aparelho, há
  fallback automático pra DXVK 2.6.9 + PanVK faux123 rc17 (esse caminho de
  fallback ainda não foi exercitado em falha real no aparelho testado).
- Todas as outras opções continuam disponíveis pra você testar:
  DXVK 1.9.2 / 2.6.9 / 1.10.3-async / 3.2.1 e drivers
  Auto / Turnip / System / FristOneRR / faux123 / custom (importado).

### Botões experimentais

- **Workers nos núcleos fortes (experimental)** — deixa os workers do jogo
  usarem também os núcleos fortes, abaixo da thread principal. Vale a partir
  do próximo início do jogo. Vem **ligado por padrão** (foi assim na sessão provada). O mecanismo funciona, mas **ganho de FPS não foi
  provado** — teste a mesma cena ligado e desligado.
- **Núcleos de CPU** (Auto → 6 → 4 → 8) — quantos núcleos o jogo pode usar.
  Auto deixa o sistema decidir. O valor 4 ainda não foi testado.

O jogo tem um **Quick Menu estilo Steam Deck** durante a gameplay e o
launcher tem fundo animado com música.

## Problemas conhecidos (honesto)

- **FPS 16–22 sustentado nas áreas pesadas, quedas até ~9,6** no aparelho
  testado; gargalo de CPU.
- **Um efeito específico não compila** (panic `kfail470` do driver PanVK num
  shader; o driver desliga esse caminho pelo resto da sessão. Na sessão
  provada o jogo seguiu rodando — isso não é garantia pra todo trecho).
- **RAM apertada** e possíveis engasgos de áudio nas áreas pesadas.
- **Vídeos faltantes** sem os `.mp4` convertidos (ver acima).
- **Aquecimento** em sessão longa, com queda de desempenho.
- Jogo **não foi zerado** nesta versão; bugs em trechos não testados são possíveis.
- Adreno e outros aparelhos: **não testado**.

## Créditos e licenças

- **Upstream:** [XHYN-PH/project-biohazard](https://github.com/XHYN-PH/project-biohazard),
  baseado no runtime Android original de [zwaetschge](https://github.com/zwaetschge).
  Este repo é um fork focado em Mali.
- **DXVK** (doitsujin e contribuidores; DXVK Native de Joshua Ashton;
  a 2.6.9 é o fork dxvk-gplall de Digger1955) — zlib/libpng.
- **Mesa / PanVK / Turnip** — MIT. Builds de driver PanVK de **faux123**
  (rc17) e **FristOneRR** (v4.0.1); Turnip via Mesa/AdrenoToolsDrivers.
- Cranelift (Apache-2.0 com exceção LLVM), iced-x86 (MIT), SDL3 (zlib),
  libadrenotools (BSD-2), stb (MIT/Unlicense).
- Código deste projeto: **MIT** (ver `LICENSE`). Detalhes completos em
  `THIRD_PARTY_NOTICES.md`.
- Resident Evil é marca da Capcom. Projeto de fã, não oficial, sem afiliação.
  Você precisa possuir o jogo legalmente pra usar isto.

