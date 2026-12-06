# IMAC 2011 STILL ALIVE

<img src="./thumb.jpeg" alt="project thumb"/>

> **Usando alta magia moderna para ressuscitar um dinossauro da Apple de +10 anos.**
> 
> `Este playbook reúne todo o passo a passo que sigo para preparar meus sistemas Linux para o dia a dia como dev.O objetivo é adaptar a interface, o terminal e os recursos de hardware para garantir fluidez e alto desempenho.`
---

## Ambiente Utilizado

* **Sistema Operacional**: `Linux Mint XFCE`
* **Máquina Utilizada**:
  * **Modelo**: `iMac 2011 (21.5 polegadas)`
  * **Processador**: `Intel i5-2400S (4) @ 3.300GHz`
  * **GPU**: `AMD Radeon HD 6750M (512MB)`
  * **Memória RAM**: `16GB DDR3 1333 MHz`

## Tópicos

1. [Configurações Iniciais](#configurações-iniciais)
   * [Fontes do sistema](#fontes-do-sistema)
   * [Temas](#temas)
   * [Atalho nos cantos](#atalho-nos-cantos)
2. [Opções da Área de Trabalho](#opções-da-área-de-trabalho)
   * [Instalando temas de ícones](#instalando-temas-de-ícones)
   * [Temas de aplicativos](#temas-de-aplicativos)
   * [Customizando o terminal](#customizando-o-terminal)
   * [Instalando uma Nerd Font](#instalando-uma-nerd-font)
   * [Aplicando um tema pronto (`kitten themes`)](#aplicando-um-tema-pronto-kitten-themes)
   * [Customização avançada](#customização-avançada)
3. [Otimizando o Linux no Mac](#otimizando-o-linux-no-mac)
   * [Controle de ventoinhas](#controle-de-ventoinhas)
   * [Driver gráfico AMD](#driver-gráfico-amd)
   * [Gerenciamento de memória](#gerenciamento-de-memória)
     * [ZRAM](#zram)
     * [`vm.swappiness` e `vm.vfs_cache_pressure`](#vmswappiness-e-vmvfs_cache_pressure)

---

## Configurações Iniciais

Com o sistema instalado, vamos começar abrindo o menu de configurações do sistema, clicando em **Efeitos** e aplicando os seguintes ajustes:

* Efeitos na área de trabalho e janela: **ativado**
* Efeitos em caixa de diálogo: **ativado**
* Efeitos em menus: **ativado**
* Animação de início de sessão: **ativado**
* Efeito de esmaecimento: **ativado**
* Efeitos em janelas: **ativado**
* Novas janelas ou desminimizando as existentes: **mover**
* Fechar janelas: **voar**
* Minimizando janelas: **esmaecer**
* Redimensionando e ladrilhando janelas: **ativado**

### Fontes do sistema

Agora vamos alterar a tipografia. O pacote padrão que vem com o Linux Mint possui um repertório utilizável, porém a grande vantagem do Linux é o poder de customização — por isso, utilizaremos fontes personalizadas:

```shell
# 1. Criamos a pasta responsável por armazenar as fontes para todos os usuários do sistema
# /usr/local/share/fonts/ -> armazena globalmente as fontes
# google-fonts -> exemplo de pasta organizada por família/coleção =)
sudo mkdir -p /usr/local/share/fonts/google-fonts

# 2. Copiamos os arquivos de fonte baixados para a pasta criada
sudo cp ~/Downloads/[pasta_com_a_sua_fonte]/*.ttf /usr/local/share/fonts/google-fonts/

# 3. Garantimos que todos os usuários tenham permissão de leitura nos arquivos
sudo chmod 644 /usr/local/share/fonts/google-fonts/*.ttf

# 4. Atualizamos o cache de fontes do sistema
sudo fc-cache -fv

# Opcional: caso prefira copiar via interface gráfica (Thunar é o padrão no XFCE)
cd /usr/local/share/fonts/google-fonts/
thunar .
```

Com as fontes copiadas, acesse **Configurações > Seleção de fontes** e escolha a fonte desejada:

* Normalmente utilizo uma fonte customizada ou a **URW Gothic Book**.

Na aba de configurações de fonte, os ajustes ficam da seguinte maneira:

* Fator de escalonamento: **1.0** *(ajuste conforme necessário)*
* Efeito Hinting: **completo**
* Suavização: **RGBA**
* Ordem do RGBA: **RGBA**

### Temas

Os temas permitem customizar o sistema operacional entre os modos claro, escuro, misto (algumas partes da interface em modo escuro e outras em modo claro) e alto contraste, além de disponibilizar estilos como **Adwaita** (mais minimalista) e **Mint** (mais colorido). Como prefiro algo mais sóbrio, optei pelo estilo **Adwaita** com tema escuro.

### Atalho nos cantos

Com esta opção habilitada, ao passar o mouse nos cantos da área de trabalho, é exibida uma seleção para alternar entre outras áreas de trabalho.

* Caso essa opção seja ativada, recomendo definir um atraso de **no mínimo 100ms**.

---

## Opções da Área de Trabalho

Como ajustamos há pouco os atalhos dos cantos, vamos configurar também o comportamento dos espaços de trabalho:

* Habilitar notificações na tela dos espaços de trabalho: **ativado**
* Permitir circular pelos espaços de trabalho: **ativado**
* Usar espaços de trabalho somente no monitor primário: **desativado**
* Exibição do modo em grade: **ativado**

### Instalando temas de ícones

O Linux permite instalar diferentes pacotes de ícones para a interface gráfica. Antes de baixá-los, vamos habilitar o suporte ao **Snap** no Linux Mint.

Enquanto o `apt` gerencia pacotes **nativos** da distribuição (núcleo do sistema, drivers e bibliotecas base), o **Snap** distribui pacotes **universais** isolados. Um não substitui o outro — **ambos trabalham juntos**, permitindo instalar ferramentas e pacotes que não estão nos repositórios oficiais:

```shell
# Movemos o arquivo de preferência que bloqueia a instalação do Snap no Mint
sudo mv /etc/apt/preferences.d/nosnap.pref /etc/apt/preferences.d/nosnap.bak

# Atualizamos o cache e instalamos o snapd
sudo apt update
sudo apt install snapd

# Testamos a instalação
sudo snap install hello-world
```

Com o Snap configurado, podemos instalar facilmente os pacotes de ícones. Os temas que mais gosto são: `whitesur`, `tela-icons`, `papirus` e `we10x`:

```shell
# Instalando o WhiteSur
sudo snap install icon-theme-whitesur --edge

# Instalando o Tela Icons
sudo snap install tela-icons

# Nota: o Papirus já vem instalado por padrão no sistema =)

# Instalando o We10X via GitHub
git clone https://github.com/yeyushengfan258/We10X-icon-theme.git
cd We10X-icon-theme
./install.sh
```

Com os temas instalados, acesse **Configurações > Temas > Configurações avançadas** (ou **Aparência** no XFCE):
* Nessa seção é possível customizar **cursor, aplicativos, ícones e área de trabalho**.
* Clique em **Ícones** e selecione o tema desejado.

#### Temas de aplicativos

Para finalizar a customização visual do sistema, vamos instalar temas para as janelas e aplicativos. Os dois que costumo utilizar são o **Arc** e o **Orchis**:

* **Instalando o Arc Theme:**

```shell
sudo apt update
sudo apt install arc-theme
```

* **Instalando o Orchis Theme:**

```shell
sudo apt update
sudo apt install git gtk2-engines-murrine gtk2-engines-pixbuf

git clone https://github.com/vinceliuice/Orchis-theme.git
cd Orchis-theme
./install.sh
```

Após a instalação, basta abrir as configurações de aparência do sistema e aplicar o tema escolhido.

### Customizando o terminal

Em vez de usar o terminal padrão do sistema, utilizaremos um emulador com aceleração via GPU: o **Kitty**.

* **Instalando o Kitty:**

```shell
curl -L https://sw.kovidgoyal.net/kitty/installer.sh | sh /dev/stdin
```

* **Criando links simbólicos e integrando ao menu de aplicativos:**

```shell
mkdir -p ~/.local/bin ~/.local/share/applications
ln -sf ~/.local/kitty.app/bin/kitty ~/.local/kitty.app/bin/kitten ~/.local/bin/
cp ~/.local/kitty.app/share/applications/kitty.desktop ~/.local/share/applications/
sed -i "s|Icon=kitty|Icon=$(readlink -f ~)/.local/kitty.app/share/icons/hicolor/256x256/apps/kitty.png|g" ~/.local/share/applications/kitty*.desktop
sed -i "s|Exec=kitty|Exec=$(readlink -f ~)/.local/kitty.app/bin/kitty|g" ~/.local/share/applications/kitty*.desktop
```

* Para validar a instalação, pesquise por `kitty` no menu do sistema e verifique se o terminal abre normalmente sem erros.

### Instalando uma Nerd Font

Sem uma Nerd Font, ícones, pastas e glifos de linguagens aparecem quebrados no terminal, prejudicando a leitura. A fonte utilizada neste setup é a **JetBrainsMono Nerd Font**:

* Baixe, extraia na pasta de fontes do usuário e atualize o cache:

```shell
mkdir -p ~/.local/share/fonts
cd ~/.local/share/fonts && curl -fLO https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip
unzip -o JetBrainsMono.zip -d JetBrainsMono && rm JetBrainsMono.zip
fc-cache -fv
```

* Execute `fc-list | grep -i "JetBrainsMono"` e confirme que os arquivos `.ttf` são listados.

### Aplicando um tema pronto (`kitten themes`)

O Kitty conta com um seletor interativo com centenas de temas que grava a escolha automaticamente no arquivo de configuração:

```shell
kitten themes
```

* Navegue com as setas ou digite o nome do tema (ex.: `Tokyo Night`), pressione **Enter** e escolha **Modify kitty.conf**.
* Caso prefira aplicar o tema diretamente sem abrir a interface interativa, informe o nome do tema no comando:

```shell
kitten themes --reload-in=all "Catppuccin-Mocha"
```

### Customização avançada

Para controle granular sobre fonte, transparência, cursor, abas e atalhos, edite diretamente o arquivo de configuração:

```shell
nano ~/.config/kitty/kitty.conf
```

---

## Otimizando o Linux no Mac

Nesta etapa, aplicaremos ajustes específicos para o hardware do **iMac 2011**, corrigindo incompatibilidades comuns entre componentes da Apple e o kernel Linux para extrair o máximo de desempenho e estabilidade térmica.

### Controle de ventoinhas

No macOS, o controle das ventoinhas é gerenciado nativamente pelo SMC (*System Management Controller*). No Linux Mint / Ubuntu, elas costumam operar em rotações muito baixas por padrão, fazendo a GPU AMD aquecer excessivamente sob carga. Para corrigir isso, instalamos o **`mbpfan`**:

```shell
sudo apt update && sudo apt install mbpfan
sudo systemctl enable --now mbpfan
```

### Driver gráfico AMD

A série **Radeon HD 6750M/6770M** do iMac 2011 utiliza o driver open-source `radeon` (e não o `amdgpu`). Para eliminar *screen tearing* (rasgos na imagem) e engasgos na renderização da interface:

* Crie e edite o arquivo `/etc/X11/xorg.conf.d/20-radeon.conf`:

```shell
sudo nano /etc/X11/xorg.conf.d/20-radeon.conf
```

* Insira o seguinte conteúdo no arquivo:

```text
Section "Device"
    Identifier "Radeon"
    Driver "radeon"
    Option "TearFree" "on"
    Option "AccelMethod" "glamor"
EndSection
```

### Gerenciamento de memória

Para otimizar o uso dos 16GB de RAM em cargas de trabalho pesadas (containers, IDEs e múltiplas abas), combinamos o **ZRAM** com ajustes nos parâmetros de paginação do kernel.

#### ZRAM

O **ZRAM** cria um dispositivo de bloco compactado diretamente dentro da própria memória RAM para atuar como área de troca (*swap*).

* **Como funciona:** Quando a memória física começa a encher, o kernel Linux compacta páginas inativas (usando algoritmos rápidos como `lz4` ou `zstd`) e as mantém na própria RAM, evitando gravações lentas no SSD ou HD.

```shell
sudo apt install zram-config
```

#### `vm.swappiness` e `vm.vfs_cache_pressure`

O parâmetro **`vm.swappiness`** (escala de `0` a `200`, padrão `60` no Ubuntu/Mint) define o nível de agressividade com que o kernel move páginas de memória anônimas (dados de aplicações) da RAM física para o espaço de swap:

* **Valores altos (ex.: `60`–`100`):** O kernel move dados para o swap cedo para liberar RAM para cache de disco, o que pode gerar engasgos se o swap estiver em disco físico.
* **Valores baixos (ex.: `10`):** Instrui o kernel a manter os processos ativos (Docker, VS Code, navegador) na RAM física pelo máximo de tempo possível, recorrendo ao swap apenas quando a memória estiver realmente próxima do limite.
* Já a redução do **`vm.vfs_cache_pressure`** (padrão `100` $\rightarrow$ `50`) faz o kernel reter por mais tempo em cache as informações de diretórios e *inodes* do sistema de arquivos, acelerando operações repetitivas de leitura.

```shell
echo "vm.swappiness=10" | sudo tee -a /etc/sysctl.conf
echo "vm.vfs_cache_pressure=50" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

