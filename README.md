# Biohazard 7 — Resident Evil 7 no Android (versão Mali)

*[English version](README.en.md)*

`Versão 1.0.1` · `Mali-G57 / Helio G99 testado` · `Adreno não testado`

**Versão 1.0.1** (versionCode 73) — ícone corrigido e mais legível sobre a 1.0.0, primeira versão pública do Biohazard 7.

Rode o **Resident Evil 7: Biohazard de PC (Windows, DirectX 11)** no Android.

## Índice

- [Versão do jogo](#versão-do-jogo)
- [Pra quem é esta versão](#pra-quem-é-esta-versão)
- [Desempenho — sem promessa](#desempenho--sem-promessa)
- [Requisitos](#requisitos)
- [O que funciona / o que não funciona](#o-que-funciona--o-que-não-funciona)
- [Instalação](#instalação)
- [Saves](#saves)
- [Controles e interface](#controles-e-interface)
- [Vídeos (cutscenes)](#vídeos-cutscenes)
- [Presets por celular (Mali)](#presets-por-celular-mali)
- [Problemas conhecidos (honesto)](#problemas-conhecidos-honesto)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Como reportar bug](#como-reportar-bug)
- [Roadmap](#roadmap)
- [Créditos e licenças](#créditos-e-licenças)

## Versão do jogo

> **O que isto é — e o que não é**
> - A versão usada é a de **PC Windows, DirectX 11 non-RT** (sem ray tracing),
>   com executável **x86_64** (`re7.exe`). A instalação/pasta de arquivos
>   usada tem **aproximadamente 15 GB** — é essa versão de PC, nesse tamanho
>   aproximado, que você precisa ter.
> - **Não é um port nativo.** O jogo de PC roda via **tradução de código
>   x86_64 → ARM64** (JIT) + **DXVK** traduzindo Direct3D 11 → Vulkan, com um
>   runtime de compatibilidade fazendo o papel das funções do Windows.
> - **Não é a versão de Xbox, PlayStation, Switch nem iOS.** Arquivos dessas
>   plataformas **não servem** aqui — só os arquivos da versão de PC acima.
> - **Não inclui o jogo.** Nenhum arquivo do RE7 vem no APK nem neste repo, e
>   **não há link de download do jogo** aqui. Você precisa da **sua cópia legal
>   de PC** (branch **DirectX 11 non-RT**) e traz os arquivos dela.
> - Projeto não oficial, sem afiliação com a Capcom.

## Pra quem é esta versão

Esta é a versão focada em **GPU Mali**. Foi testada de verdade em um aparelho:

- **Mali-G57 / Helio G99, 8 GB de RAM** — gameplay real provado (sessões de
  5,7–13,4 min, sem crash, na build 6.0.4).

**Atenção à versão:** a sessão de gameplay provada foi na build **6.0.4**.
O APK **1.0.1** linkado abaixo ainda **não tem uma sessão equivalente
provada** no aparelho testado.

**Adreno:** pode funcionar (o driver Turnip está incluído como opção), mas
**nunca foi testado** nesta versão. Sem promessa. Outros aparelhos Mali,
Immortalis e Xclipse também não foram testados.

## Desempenho — sem promessa

No aparelho testado, com o preset **Celular intermediário**: **30 fps nos
trechos leves, 16–22 fps sustentados nas áreas pesadas, com quedas até ~9,6 fps**. O gargalo é a CPU (tradução de código), não a
GPU. Não espere 30 fps estáveis o jogo todo, e espere **aquecimento** em
sessões longas. A RAM fica apertada (11–13% livre num aparelho de 8 GB).

## Requisitos

- Android **10 ou mais novo** (minSdk 29), processador **ARM64**.
- GPU com Vulkan. Testado: Mali-G57.
- **8 GB de RAM recomendados** (foi o aparelho testado; menos que isso não foi testado).
- Espaço livre: considere **~15 GB** pros arquivos do jogo (tamanho
  aproximado da instalação/pasta da versão de PC usada) **mais** espaço pros
  caches (o APK já traz um cache JIT embutido de ~283 MB, então ele é grande).
- Sua cópia de PC do RE7 (~15 GB), branch **DirectX 11 non-RT** (`re7.exe`,
  `re_chunk_000.pak` e os demais arquivos/patches correspondentes).

## O que funciona / o que não funciona

### Funciona (provado no Helio G99)

- Gameplay real em sessões de 5,7–13,4 min, sem crash (build 6.0.4; o
  pacote 1.0.1 linkado ainda não tem sessão equivalente provada).
- Quick Menu estilo Steam Deck durante a gameplay.
- Save (ver [Saves](#saves)).
- Áudio do jogo.
- HUD com contador de FPS.
- Launcher com fundo animado e música.

### Não funciona / limitações

- **Um efeito específico não compila** (panic `kfail470` do driver PanVK num
  shader; o driver desliga esse caminho pelo resto da sessão).
- **Vídeos sem o `.mp4` convertido podem não aparecer** (ver
  [Vídeos](#vídeos-cutscenes)).
- O jogo **não foi zerado/testado inteiro** nesta versão; trechos não testados
  podem ter bugs.
- **Adreno não testado** (nem outros Mali/Immortalis/Xclipse).
- FPS nas áreas pesadas: **16–22 sustentados, quedas até ~9,6** no aparelho
  testado.
- **RAM apertada** e **aquecimento** em sessões longas.

## Instalação

1. Baixe o **APK** no [artefato da build 1.0.1 (link temporário)](https://github.com/lucasfrasco104-rgb/project-biohazard/actions/runs/50360698024/artifacts/17256406338) e instale.
   É um artefato temporário de build; não conte que ele fica no ar pra sempre.
   Baixar artefato do GitHub Actions pode exigir login no GitHub.
2. Abra o app e importe os arquivos do **seu** jogo: **Escolher pasta**
   ou **Escolher pacote de dados (ZIP)** — a pasta/ZIP que contém
   `re7.exe`, `re_chunk_000.pak` e o resto dos arquivos da sua cópia de PC
   DirectX 11 non-RT.
   - Por baixo, os arquivos ficam normalmente em
     `Android/data/ch.plum.re7recomp/files/game` (pode ser no cartão SD;
     a Ajuda do app mostra o destino exato).
3. Escolha o preset do seu celular (ver tabela abaixo) e toque em **Jogar**.
   Na 1.0.1, o botão de perfil da tela principal **pode travar ao trocar de
   preset** (ver [Problemas conhecidos](#problemas-conhecidos-honesto)); se
   **Configurações → Gráficos** estiver disponível na sua build, prefira
   ajustar por lá.
   A primeira abertura pode demorar mais enquanto caches são preparados —
   não feche o app no meio achando que travou.

## Saves

O save fica em `Android/media/ch.plum.re7recomp/saves`.

Save de **PC** e save do **Winlator** estão no **formato esperado** por
esta versão, mas precisam ser **renomeados assim** ao colocar nessa pasta.
Atenção: o **carregamento de save vindo do Winlator ainda não foi
confirmado** em teste — trate como tentativa, não como garantia:

| Nome original (PC / Winlator) | Nome nesta versão |
|---|---|
| `data000.bin` | `win64_save_data000.bin` |
| `data00-1.bin` | `win64_save_data00-1.bin` |
| `data001slot.bin` | `win64_save_data001slot.bin` |
| `data002slot.bin` | `win64_save_data002slot.bin` |

**Faça backup antes de substituir** qualquer save que já esteja lá — se algo
der errado, você volta atrás sem perder progresso.

## Controles e interface

O que está provado nesta versão:

- **Quick Menu estilo Steam Deck** durante a gameplay.
- **HUD com contador de FPS** (ligado ou desligado conforme o preset).
- **Launcher com fundo animado e música.**

Este README não documenta um mapeamento específico de controle/gamepad/toque
além disso — use os controles que o próprio app/jogo apresentam na tela e no
Quick Menu, sem assumir mapeamento de outra versão/plataforma.

## Vídeos (cutscenes)

Os vídeos do jogo rodam a partir de `.mp4` convertidos em
`Android/data/ch.plum.re7recomp/files/user/videos_mp4/`.
O app escreve a lista do que falta em
`Android/data/ch.plum.re7recomp/files/user/videos_mp4_faltantes.txt` —
sem o mp4 correspondente, aquele vídeo pode não aparecer.

Pra preencher: converta os vídeos da **sua** cópia do jogo pra `.mp4` e
renomeie cada um conforme a lista (nomes esperados no formato `<hash>.mp4`
ou `<tamanho>.mp4`, exatamente como aparecem em
`videos_mp4_faltantes.txt`), colocando na pasta `videos_mp4/`.

## Presets por celular (Mali)

**Atenção (1.0.1):** o botão de perfil da tela principal, que alterna
**Celular fraco → Celular intermediário → Celular de alto nível → Personalizado**,
**pode travar ao trocar de preset** — o ciclo pode travar (ver
[Problemas conhecidos](#problemas-conhecidos-honesto)). Se
**Configurações → Gráficos** estiver disponível na sua build, prefira
ajustar por lá; o guia de presets também está nessa tela, dentro do app.

| Preset | Processadores indicados | O que aplica |
|---|---|---|
| **Celular fraco** | Helio G85/G88, Dimensity 700/810 | Gráficos Baixo, 960 de largura, interlaced ligado, trava 30 fps, VRAM 1800, 2 threads de shader, HUD desligado, limite térmico adaptativo ligado |
| **Celular intermediário** | **Helio G99 (testado)**, Dimensity 1080/1100 | Config usada na sessão provada do G99 (build 6.0.4): gráficos Baixo, 960×432 (na tela testada), interlaced ligado, trava 30 fps, VRAM 1800, 3 threads de shader, HUD ligado |
| **Celular de alto nível** | Dimensity 1300/8100/8200 ou mais forte | Gráficos Equilibrado, 1280 de largura, interlaced automático, trava 48 fps, VRAM 3072, 3 threads de shader, HUD ligado — qualidade maior, **sem promessa de FPS** |

Feito pra GPU **Mali**. Só o **Helio G99 foi testado** de verdade; outros
Mali e **Adreno podem funcionar, mas não foram testados**. Nenhum FPS é
prometido por processador — as indicações de chip são ponto de partida, não
garantia.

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
  do próximo início do jogo. Vem **ligado por padrão** (foi assim na sessão
  provada da 6.0.4); se você já tinha escolhido outra coisa antes, **sua
  escolha salva vence o padrão**. Nem o mecanismo nem ganho de FPS têm
  **prova em teste A/B** (a sessão provada rodou com ele ligado, sem baseline
  desligado) — teste a mesma cena ligado e desligado antes de concluir.
- **Núcleos de CPU** (Auto → 6 → 4 → 8) — quantos núcleos o jogo pode usar.
  Auto deixa o sistema decidir. O valor 4 ainda não foi testado.

## Problemas conhecidos (honesto)

- **Botão de trocar preset pode travar (1.0.0 e 1.0.1):** ao alternar pelo botão de
  perfil da tela principal, o ciclo de presets pode travar. Se
  **Configurações → Gráficos** estiver disponível na sua build, ajuste por
  lá em vez de ficar ciclando pelo botão.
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

## FAQ

**É um port nativo?**
Não. É a versão de PC Windows (DirectX 11 non-RT, x86_64) rodando via
tradução x86_64 → ARM64 (JIT) + DXVK (Direct3D 11 → Vulkan).

**Serve a versão de Xbox / PlayStation / Switch / iOS?**
Não. Arquivos dessas plataformas não servem. Só a versão de PC Windows
DirectX 11 non-RT.

**O jogo vem incluído? Tem link de download do jogo?**
Não e não. Nenhum arquivo do RE7 vem no APK nem neste repo. Você traz os
arquivos da sua cópia legal de PC.

**Roda em Adreno?**
Não foi testado. O driver Turnip está incluído como opção, então pode
funcionar, mas sem nenhuma promessa.

**Quantos FPS vou ter?**
Só há número provado no Helio G99/Mali-G57: 30 fps em trechos leves, 16–22
sustentados nas áreas pesadas, quedas até ~9,6. Pra qualquer outro chip, não
há FPS prometido.

**Precisa de root?**
Não, pelos passos descritos aqui: a instalação é APK normal + importação
dos seus arquivos pelo app, e esses passos **não pedem root**.

**Por que esquenta e a RAM fica apertada?**
Porque o celular está traduzindo código x86_64 pra ARM64 e Direct3D 11 pra
Vulkan em tempo real, além de rodar o jogo. O gargalo provado é a CPU, a RAM
ficou com 11–13% livre no aparelho de 8 GB testado, e sessões longas esquentam
o aparelho e derrubam o desempenho.

**Save do Winlator (ou do PC) serve?**
É o formato esperado, renomeando os arquivos conforme a tabela em
[Saves](#saves) — mas o carregamento de save vindo do Winlator ainda não
foi confirmado em teste, então não é garantia. Faça backup antes de
substituir.

**Deu tela preta. E agora?**
Ver [Troubleshooting](#troubleshooting): confira os arquivos, volte à config
do preset intermediário (sem ficar ciclando pelo botão de preset, que pode
travar na 1.0.1 — use Configurações → Gráficos se estiver disponível) e aos
padrões de driver/DXVK antes de mexer em qualquer outra coisa.

## Troubleshooting

### Tela preta

1. Confira se os arquivos importados são da versão de **PC Windows DirectX 11
   non-RT**, completos — `re7.exe`, `re_chunk_000.pak` e o resto. Arquivo de
   outra plataforma ou branch com ray tracing não serve.
2. Volte à config do preset **Celular intermediário** (a usada na sessão
   provada do G99) e teste de novo antes de personalizar — sem ficar
   ciclando pelo botão de preset da tela principal, que pode travar na
   1.0.1; se **Configurações → Gráficos** estiver disponível, ajuste por lá.
3. Deixe **driver em Auto** e o **DXVK padrão** dos presets.
4. Não mexa em flags/opções experimentais que você não conhece tentando
   "consertar" — volte aos padrões primeiro.
5. Na primeira abertura, espere: preparar cache demora e pode parecer travado.

### FPS baixo

- Use a config do preset **Celular fraco**, mesmo que seu chip pareça
  aguentar mais — ajuste por **Configurações → Gráficos**, se essa tela
  estiver disponível na sua build, em vez de depender só do botão de preset
  da tela principal (que pode travar ao trocar na 1.0.1).
- Feche outros apps antes de jogar (RAM é apertada).
- Deixe o celular esfriar; calor derruba o desempenho.
- Tire o carregador durante o jogo se ele estiver esquentando o aparelho.
- Lembre: 16–22 fps nas áreas pesadas é o comportamento provado no G99, não
  necessariamente um defeito do seu aparelho.

### Ícone antigo na tela inicial

Se o ícone/nome antigo continuar aparecendo depois de atualizar, é cache do
launcher do Android: remova o atalho da tela inicial e adicione o app de novo.

### Contador de FPS

O contador do HUD é uma medição, não uma promessa. Compare sempre a **mesma
cena/trecho** ao testar presets ou botões experimentais — trecho leve e área
pesada dão números bem diferentes, e é assim mesmo no aparelho testado.

## Como reportar bug

Abra uma issue neste repo:
[github.com/lucasfrasco104-rgb/RE7-Mali-Android/issues](https://github.com/lucasfrasco104-rgb/RE7-Mali-Android/issues)

Inclua, pra dar pra reproduzir:

- Aparelho, chip (SoC), GPU, RAM e versão do Android.
- Versão do app (ex.: 1.0.0).
- Preset usado (e qualquer opção fora do padrão: DXVK, driver, botões
  experimentais).
- Trecho do jogo onde acontece e o que você fez até acontecer.
- Log/diagnóstico exportado pelo app, se disponível no seu caso.

**Não envie arquivos do jogo nem save pessoal** na issue.

## Roadmap

Sem datas e sem promessas — é a direção, não um compromisso:

- Testar em Adreno e em outros aparelhos Mali.
- Corrigir o efeito que não compila (`kfail470`) via driver.
- Melhorar a experiência dos vídeos (`.mp4` faltantes).
- Estabilidade e FPS, dentro do limite honesto da tradução de código.
- Publicar a capa neste repo e passar a gerar os builds (CI) aqui mesmo,
  em vez de depender de artefato temporário de build.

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
