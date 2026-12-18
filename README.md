# Blackout — Navegador Privado, Leve e Blindado

> **Apague os rastros. Assuma o controle.**  
> Construído para quem se recusa a ser monitorado. Leve por natureza, blindado por padrão: bloqueio nativo de anúncios e *cryptojacking*, Anti-Fingerprinting, rede Tor integrada, cofre cifrado pelo Windows e plugins sob demanda — **com zero telemetria**.

---

## Downloads (Última Versão)

Baixe pelo site oficial: **[blackoutweb.amplificagroup.com](https://blackoutweb.amplificagroup.com/)**. Os links abaixo são do site.

| Plataforma | Arquitetura / Tipo | Download |
| :--- | :--- | :--- |
| **Windows 64-bit** | Windows 10 / 11 (x64) · Instalador único | [**Baixar `Instalar-Blackout.exe`**](https://blackoutweb.amplificagroup.com/downloads/Instalar-Blackout-Site.exe) |
| **Windows 32-bit** | Windows 10 / 11 (x86) · Instalador único | [**Baixar `Instalar-Blackout-x86.exe`**](https://blackoutweb.amplificagroup.com/downloads/Instalar-Blackout-x86-Site.exe) |
| **Linux** | Instalador bash (`.sh`) | [**Baixar `Instalar-Blackout-Linux.sh`**](https://blackoutweb.amplificagroup.com/downloads/Instalar-Blackout-Linux-Site.sh) |
| **macOS** | Apple Silicon & Intel (`.dmg`) | *Em breve nas [Releases](https://github.com/WerikoEntusiasta/meu-navegador-versoes/releases)* |

> Todo pacote e plugin oficial é verificado por **assinatura criptográfica RSA e hash SHA-256** antes de ser aplicado no seu computador.

---

## Defesa em Camadas

- **Bloqueador Nativo + Anti-Crypto**: bloqueia anúncios, rastreadores e scripts conhecidos de *cryptojacking* diretamente no motor de rede, com contador em tempo real ao passar o mouse no escudo.
- **Anti-Fingerprinting Ativável**: botão dedicado na barra superior que mascara Canvas, `AudioContext` e dados de hardware para impedir identificação sem cookies.
- **Bloqueio de Acesso à Rede Local**: botão ao lado do escudo que impede sites da internet de acessarem ou varrerem seu PC (`localhost`) e seu roteador (`192.168.x.x`).
- **Bloqueio de Vazamento WebRTC (Opcional)**: proteção adicional em *Ajustes > Segurança* para impedir vazamento de IP real mesmo em VPN.
- **Guia Privada + Rede Tor**: navegue sem deixar histórico ou roteie suas abas pela rede Tor integrada com 1 clique (com bloqueio automático de downloads em abas Tor).
- **AegisVault & Vazamentos**: cofre de senhas cifrado localmente pelo Windows (DPAPI) com verificação de senhas vazadas (*k-anonymity*) e checagem de vazamentos de e-mail.
- **Anti-Phishing & DNS Seguro**: alerta imediato contra domínios imitadores (*Homograph/Punycode*) e suporte nativo a DNS criptografado (Cloudflare, Quad9, AdGuard, Google).
- **Câmera Virtual & Trava**: substitua sua câmera real por um avatar/imagem nas permissões dos sites e proteja o acesso ao navegador com trava por **Windows Hello**.
- **Alerta de Downloads Executáveis**: confirmação explícita antes de baixar `.exe`, `.msi`, `.bat`, `.ps1`, `.vbs`, `.scr` ou `.hta`.

---

## Controle por Domínio e Arquitetura Enxuta

- **Regras individuais por site**: no menu do escudo, defina se um domínio pode rodar JavaScript, qual o zoom padrão e se o bloqueador fica ativo ou pausado.
- **Zero peso morto**: painéis e plugins não consomem memória em segundo plano quando estão fechados, e abas paradas hibernam automaticamente.
- **Split View até 4 telas (`Ctrl+Shift+D`)**: compare páginas, código ou vídeos lado a lado na mesma janela com divisores arrastáveis.
- **Perfis Isolados & Multi-Contas**: separe **Pessoal**, **Trabalho** e **Dev** (ou múltiplas contas do mesmo site) com cookies e sessões independentes.
- **PWA Blackout Remoto**: gere um QR Code e controle guias, mídia, volume e cursor pelo celular na mesma rede Wi-Fi, sem instalar app.
- **Produtividade nativa**: Pesquisa rápida de guias (`Ctrl+Shift+A`), arrastar links para a barra de abas, autocompletar na barra de endereços, Leitor de PDF embutido, Modo Leitura (`F9`), Tradutor, Captura de tela (`Ctrl+Shift+S`), Lucid Mode e Instalação de qualquer site como App no Windows.

---

## Marketplace de Plugins Sob Demanda

Instale apenas o que você vai usar — todos os pacotes são assinados e verificados por SHA-256:

- **IA & Notas**: Chat com IA (API própria ou modelo local) e Bloco de notas Markdown cifrado (com gravador de voz `.wav`).
- **Mídia & Rede**: YouTube Downloader (`yt-dlp` com validação SHA-256 para MP3/MP4), Detector de Música, Lo-Fi no Spotify, YouTube Interface Limpa, SponsorBlock, Snapdrop (envio de arquivos na rede local), Monitor de Rede e Velocímetro (Speedtest).
- **Privacidade & Dev**: Limpador de URLs (`utm_*`, `fbclid`, `gclid`), Ofuscador Instantâneo (`Ctrl+Shift+X`), Detector de Tecnologias, Lixeira de Abas (últimas 20 fechadas) e Tradutor de Moedas.
- **Foco, Kit Web & Widgets**: To-Do, Kanban, Pomodoro, Cronômetro, Lembretes, Sons offline, Auto-Scroll, Paleta, Quadro Branco, QR SVG, Removedor de EXIF, E-mail temporário, Clima, Calendário e Status de sites.

---

## Dúvidas Rápidas (FAQ)

<details><summary><b>O Blackout envia algum dado de navegação?</b></summary>
Não. Zero telemetria por padrão. Recursos opcionais que consultam APIs externas (como clima, tradução ou verificação de vazamentos) só enviam o mínimo necessário quando você ativa ou solicita.
</details>

<details><summary><b>Os plugins consomem RAM mesmo fechados?</b></summary>
Não. Os painéis e plugins carregam sob demanda quando você abre e não ficam rodando ocultos consumindo memória quando fechados.
</details>

<details><summary><b>Como funciona a verificação das atualizações?</b></summary>
Todo pacote e plugin é verificado por assinatura criptográfica RSA e hash SHA-256 antes de ser aplicado no seu computador.
</details>

<details><summary><b>Qual a diferença entre a versão de 64 bits e 32 bits?</b></summary>
Ambas têm os mesmos recursos e instalador único (<code>.exe</code>). Use a versão 64 bits na maioria dos PCs modernos com Windows 10/11, e a 32 bits apenas em máquinas antigas com sistema x86.
</details>

<details><summary><b>O que fazem o Anti-Fingerprinting e o Bloqueio de Rede Local?</b></summary>
O Anti-Fingerprinting mascara dados de Canvas, áudio e hardware para impedir rastreamento sem cookies. O Bloqueio de Rede Local impede que sites da internet acessem ou varram seu PC (<code>localhost</code>) e seu roteador (<code>192.168.x.x</code>).
</details>

<details><summary><b>Como funcionam a Guia Privada e a Guia Tor?</b></summary>
A Guia Privada não grava histórico nem cookies ao fechar. Já a Guia Tor roteia sua navegação pela rede Tor integrada e bloqueia downloads por padrão para reforçar o anonimato.
</details>

<details><summary><b>Onde ficam salvas minhas senhas, notas e favoritos?</b></summary>
Tudo fica armazenado localmente no seu computador, com notas e cofre de senhas cifrados pelo próprio Windows (DPAPI / AegisVault).
</details>

<details><summary><b>Posso importar favoritos e senhas do Chrome, Edge ou Brave?</b></summary>
Sim. Em <i>Ajustes do navegador &gt; Importar</i>, você traz seus favoritos e senhas direto de outros navegadores ou via arquivo HTML/CSV.
</details>

<details><summary><b>Como funciona o controle remoto pelo celular (Blackout Remoto)?</b></summary>
Ao gerar o QR Code no navegador, você abre um painel leve direto no celular (na mesma rede Wi-Fi) para trocar de guia, controlar mídia, volume e cursor sem instalar app.
</details>

<details><summary><b>O Blackout é gratuito?</b></summary>
Sim, o navegador e seus plugins oficiais são gratuitos e distribuídos diretamente pelo GitHub Releases oficial.
</details>

---

## Atalhos Principais

| Atalho | Ação |
| :--- | :--- |
| `Ctrl+T` / `Ctrl+W` | Nova guia / Fechar guia atual |
| `Ctrl+Shift+T` | Reabrir última guia fechada |
| `Ctrl+Shift+N` | Nova guia privada |
| `Ctrl+Shift+D` | Split View (até 4 telas) |
| `Ctrl+Shift+A` | Pesquisar guias abertas e fechadas |
| `Ctrl+Shift+B` | Mostrar/ocultar barra de favoritos |
| `Ctrl+Shift+S` | Capturar pedaço da tela |
| `Ctrl+Shift+X` | Ofuscar/desofuscar tela (Privacy Blur) |
| `Ctrl+H` | Abrir Histórico (com favicons) |
| `F9` | Modo leitura e marca-texto |
| `Ctrl+F5` | Recarregar sem cache |
| `Ctrl+P` | Imprimir / Salvar como PDF |

---

## Criador e Links

Desenvolvido por **Werik Oliveira** ([@WerikoEntusiasta](https://github.com/WerikoEntusiasta)).

- **Releases Oficiais:** [github.com/WerikoEntusiasta/meu-navegador-versoes/releases](https://github.com/WerikoEntusiasta/meu-navegador-versoes/releases)
- **Política de Privacidade:** [POLITICA-DE-PRIVACIDADE.md](https://github.com/WerikoEntusiasta/meu-navegador-versoes/blob/main/POLITICA-DE-PRIVACIDADE.md)