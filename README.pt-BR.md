# Server — widget de servidor para Noctalia

Plugin do [Noctalia](https://github.com/noctalia-dev/noctalia) que monitora um
servidor Linux remoto por SSH: CPU, RAM, temperatura, disco, bateria e
containers Docker. Inclui **widget de barra**, **cartão na área de trabalho** e
um **painel de serviços** com atalhos de um clique para o seu homelab (Cockpit,
AdGuard, Jellyfin, qBittorrent…).

![Cartão na área de trabalho](screenshot.png)

```
[server] 42° · 7% · 42%  [apps]
```

## Recursos

- Temperatura, uso de CPU e uso de RAM direto na barra (cada um configurável)
- Bateria do notebook (%) no cartão, com barra e alerta vermelho quando baixa
- Cor de destaque configurável (vazio = tema), com vermelho preservado em alerta
- Tooltip com CPU, RAM (usada/total), swap, load, disco (`/` e um ponto de
  montagem de dados, em GB e %), containers ativos e uptime
- Fica vermelho quando a temperatura ou a RAM passam do limite configurado
- Mostra `?` quando o último dado está velho (servidor lento ou poll travado)
- Clique esquerdo: abre o Cockpit
- Clique direito: força uma atualização
- Botão de apps na barra: abre o painel de serviços
- Botões de serviços configuráveis no cartão e no painel
- Estado `offline` explícito que mantém o layout, com `—` no lugar dos valores e
  o último erro no tooltip
- Traduções em inglês e português do Brasil

## Como funciona

Quatro entries:

| Entry | Papel |
|---|---|
| `monitor` (service) | a cada N segundos roda o coletor no servidor via SSH e publica um snapshot em `noctalia.state` |
| `widget` (bar) | lê o snapshot e desenha a barra, o tooltip e o botão de serviços |
| `desktop` (desktop widget) | lê o mesmo snapshot e desenha o cartão na área de trabalho |
| `services` (panel) | lista os serviços configurados e abre cada link no navegador |

O coletor é **somente leitura**: lê `/proc`, `/sys/class/hwmon`, `df`,
`docker ps` e a bateria no sysfs. Ele só escreve um cache minúsculo de CPU em
`$XDG_RUNTIME_DIR` para calcular o delta de uso entre duas leituras.

## Requisitos

- Noctalia com suporte a plugins (`plugin_api = 33`)
- `ssh` e `jq` na máquina local
- No servidor: `jq` e acesso ao socket do Docker (usuário no grupo `docker`) se
  quiser contar containers — sem isso, o campo aparece como `—`
- Chave SSH sem senha para o host configurado (o widget roda sem terminal)

## Instalação

1. Copie o coletor para o servidor e torne-o executável:

```bash
scp scripts/server-metrics.sh myserver:/usr/local/bin/server-metrics.sh
ssh myserver 'chmod +x /usr/local/bin/server-metrics.sh'
```

2. Clone o plugin no diretório de plugins do Noctalia:

```bash
git clone https://github.com/pietrohansel/noctalia-server50 \
  ~/.local/share/noctalia/plugins/server50
```

3. Ative:

```bash
noctalia msg plugins enable pietro/server50
```

4. Adicione `server50` a uma barra em `~/.local/state/noctalia/settings.toml`
   (é o arquivo efetivo; `~/.config/noctalia/config.toml` é legado):

```toml
[widget.server50]
type = "pietro/server50:widget"
```

…e inclua o nome no `center` da barra ativa ou nos `members` de um grupo:

```toml
[bar.minimal]
center = [ "group:g2", "server50" ]
```

5. `noctalia msg config-reload`

Depois abra **Configurações → Plugins → Server** e ajuste `ssh_host` para o
alias do seu `~/.ssh/config` (ou `usuario@ip`), além de `remote_script` e
`cockpit_url` se forem diferentes dos padrões.

### Cartão na área de trabalho

Adicione o entry `pietro/server50:desktop` em
`~/.local/state/noctalia/settings.toml`. Posição e tamanho são do host
(`box_height`/`box_width = 0` deixa o cartão crescer com o conteúdo):

```toml
[desktop_widgets.widget.desktop-widget-0000000000000031]
box_height = 0.0
box_width = 0.0
cx = 1135.0
cy = 351.0
output = "DP-1"
placement_height = 1080.0
placement_width = 1920.0
rotation = 0.0
type = "pietro/server50:desktop"

  [desktop_widgets.widget.desktop-widget-0000000000000031.settings]
  show_containers = true
  show_disk = true
  show_services = true
  show_uptime = true
```

…e registre o id em `[desktop_widgets] widget_order`. Depois
`noctalia msg config-reload`. Também dá para arrastar/redimensionar pelo editor
de widgets da área de trabalho do Noctalia.

## Botões de serviços

Em **Configurações → Plugins → Server** os controles ficam no topo, antes do
catálogo:

1. **Quantidade de botões** — quantos botões do cartão aparecem (0–12).
2. **Botões do cartão** — lista ordenada de nomes. A ordem da lista é a ordem
   no cartão; use o campo do fim para adicionar e o **×** para remover. Cada
   nome precisa existir no catálogo abaixo.
3. **Botões de serviços** — catálogo `nome → URL` usado tanto pelos botões
   quanto pelo painel.

Exemplo: catálogo com AdGuard, Cockpit, Jellyfin, Nextcloud, NPM e qBittorrent;
lista `Jellyfin, AdGuard, Cockpit` e quantidade `3` mostra exatamente esses três,
nessa ordem. O restante continua acessível pelo **ver todos**.

Cada par do catálogo vira:

- um botão no cartão da área de trabalho, se o nome estiver na lista e dentro da
  quantidade configurada;
- uma linha no painel de serviços, com o ícone, o nome e a URL.

O ícone é escolhido pelo nome (AdGuard → escudo, Jellyfin → TV, Nextcloud →
nuvem, qBittorrent → download, Cockpit → painel; nomes desconhecidos usam
`link`).

Para abrir o painel:

- clique no botão de apps (`▦`) ao lado do widget na barra; ou
- clique em **ver todos** no cartão, quando o catálogo tiver mais serviços do
  que os botões exibidos.

O painel também tem **Abrir Cockpit** e **Atualizar agora**.

## Sessão do Cockpit

O cookie de sessão do Cockpit expira quando a janela/aba é fechada — não existe
"lembrar de mim". Para não pedir senha a cada clique, o plugin abre o Cockpit
numa **janela dedicada do Brave** e, se ela já existir, apenas a traz para frente:

- o primeiro clique abre a janela (ou reaproveita uma aberta);
- os cliques seguintes focam a mesma janela, sem abrir duplicatas;
- enquanto a janela ficar aberta, a sessão continua válida.

Desligue **Janela dedicada do Cockpit** (`cockpit_app_window`) para abrir numa
aba normal do navegador.

Limitações conhecidas:

- fechar a janela encerra a sessão (o próximo clique pede login de novo);
- o plugin usa `hyprctl` para focar a janela no Hyprland; em outro compositor
  ele apenas abre uma nova janela `brave --app`;
- login sem senha de forma permanente exigiria autenticação por certificado de
  cliente no Cockpit — possível, mas é uma configuração de servidor e
  navegador, não um ajuste do widget.

## Configuração

Settings do plugin (Configurações → Plugins → Server):

| Chave | Padrão | Uso |
|---|---|---|
| `ssh_host` | `myserver` | alias do `~/.ssh/config` ou `usuario@ip` |
| `remote_script` | `/usr/local/bin/server-metrics.sh` | coletor remoto |
| `cockpit_url` | `http://localhost:9090` | aberto no clique esquerdo e no botão do painel |
| `cockpit_app_window` | `true` | abre o Cockpit em janela dedicada do Brave (mantém o login) |
| `poll_seconds` | `10` | intervalo do poll (mínimo 3) |
| `warn_temp_c` | `80` | limite de temperatura |
| `warn_ram_pct` | `90` | limite de RAM |
| `accent_color` | vazio | cor do ícone e das métricas (vazio = tema) |
| `card_button_count` | `6` | quantos botões do cartão mostrar (0 oculta todos) |
| `card_buttons` | AdGuard, Cockpit, Jellyfin, Nextcloud, NPM, qBittorrent | nomes e ordem dos botões do cartão |
| `services` | AdGuard, Cockpit, Jellyfin, Nextcloud, NPM, qBittorrent, Seerr | catálogo `nome → URL` dos botões e do painel |

Settings do widget (engrenagem do widget na barra): `glyph`, `show_temp`,
`show_cpu`, `show_ram`, `show_load`, `show_services`.

Settings do cartão: `show_disk`, `show_battery`, `show_containers`,
`show_uptime`, `show_services`.

### Opções do coletor

O `server-metrics.sh` lê o ponto de montagem de dados de `DISK_PATH` (padrão
`/srv`). Se os seus dados ficam em outro lugar, rode com
`DISK_PATH=/mnt/data /usr/local/bin/server-metrics.sh`, ou edite a variável no
topo do script. O snapshot mantém as chaves `srv_pct`/`srv_used_gb`
independentemente do caminho.

## Formato do snapshot

```json
{
  "ts": 1796601763106, "host": "myserver", "uptime_s": 124873,
  "load": [0.41, 0.81, 0.61],
  "cpu": { "pct": 8, "temp_c": 44 },
  "ram": { "used_mb": 3220, "total_mb": 7829, "pct": 41 },
  "swap_used_mb": 67,
  "disk": { "root_pct": 7, "root_used_gb": 1, "srv_pct": 33, "srv_used_gb": 127 },
  "battery": { "pct": 93, "status": "Discharging" },
  "containers": { "running": 13, "total": 13 }
}
```

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| `offline` e o tooltip mostra `Permission denied (publickey)` | chave não autorizada ou `from=` amarrado a outro IP |
| `offline` com `timeout` | servidor desligado, ou `ConnectTimeout` curto demais |
| containers `—` | usuário SSH fora do grupo `docker` |
| widget some da barra | `server50` fora da lista `members`/`center` da barra ativa |
| botões de serviços não aparecem | `card_button_count = 0`, `show_services = false` nas settings do widget/cartão, ou catálogo `services` vazio |
| botão do cartão abre lugar errado | nome em `card_buttons` não confere com o nome no catálogo `services` |
| dados congelados com `?` | service parado — `noctalia msg plugins list` |
| painel abre vazio | nenhum par `nome → URL` válido em `services` |

O `plugin_api = 33` usa `noctalia.runAsync` na forma de argv (sem shell). Se o
Noctalia recusar carregar, veja `noctalia msg plugins list` e o log em
`~/.cache/noctalia/noctalia.log`.

## Licença

MIT — veja [LICENSE](LICENSE).
