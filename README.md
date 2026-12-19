# MacOS Finder Explorer

Turns the **Windows 11 File Explorer** into the **macOS Finder**, as close as
File Explorer allows, without losing any of its tools. There is nothing to set
up: the mod has no settings, and light and dark follow Windows.

> Built from **Explorer Finder Look** (by Thiago Silva), which is based on
> **[Explorer New Look](https://windhawk.net/mods/explorer-new-look)** by
> **DanRotaru** (MIT license). Quick Look's preview handlers follow the
> **Quick Look** mod by **David Ravelo** (MIT license), and the tags follow
> the **Explorer Tags** mod by **buedgik** (MIT license).

Join the Discord server **Windhawk Mods by Thiago**: https://discord.gg/RVXwxDtMPS

## What it looks like

![List view](https://raw.githubusercontent.com/brideinflame-rgb/MacOS-Finder-Explorer/main/previews/list.png)

![Quick Look](https://raw.githubusercontent.com/brideinflame-rgb/MacOS-Finder-Explorer/main/previews/quick-look.png)

![A tag's folder](https://raw.githubusercontent.com/brideinflame-rgb/MacOS-Finder-Explorer/main/previews/tags.png)

- **Finder sidebar** - full height, with **Favorites** (Quick access, Recents,
  Applications and your pinned folders), **Cloud Storage** (OneDrive) and
  **Locations** (This PC, your user folder and the drives), then **Tags**.
  Drag a favorite to reorder it, drop files on a favorite to move or copy
  them there; hold them over a favorite and its folder opens (spring-loaded
  folders). Collapse it with the toolbar button or **Ctrl+B**.
- **Eject button** - USB drives, SD cards and discs have an eject button next
  to their name in Locations, like in the Finder.
- **macOS window buttons** - close, minimize and maximize as red, yellow and
  green circles at the top left.
- **Finder toolbar** - the views (**Icons**, **List**, **Columns**,
  **Gallery**), **Group / Sort by**, **Share**, **Tags**, **More** and **Search**.
  - File Explorer has no column view or gallery: **Columns** uses its *List*
    view and **Gallery** its *Extra large icons*.
- **One tab, no tab row** - with a single tab, the folder's name is shown in
  its place. Click it for the folder's path, drag it to move the window,
  double-click it to maximize. The folder's icon shows before the name.
  The path menu also has **Add to Favorites** (or **Remove from
  Favorites**). With two or more tabs, the tabs come back.
- **Path bar** - the folder you're in and every folder above it, at the
  bottom of the window. Click a folder to go there, middle-click to open it
  in a new window, right-click for its menu.
- **Finder status bar** - `18 items, 274.2 GB available`, the size of the
  selection (folders included), and an **icon size slider**.
- **Quick Look** - select a file and press **Space**: it opens in a window
  over the middle of File Explorer. Pictures show as pictures, PDF and Office
  files through Windows' own preview, text files as text, and anything else
  (folders too) as a card with its icon, kind, size and date. The arrow keys
  move to the next file, **Open with** opens it, double-click the top for full
  screen, and **Space** or **Esc** closes it. If you use the separate Quick
  Look mod, turn it off, since both use Space.
- **Color tags** - the Finder's seven colors (Red, Orange, Yellow, Green,
  Blue, Purple, Gray). Tag the selected items with the toolbar's **Tags**
  button, the **Tags** submenu of the classic right-click menu (Show more
  options), or by dropping them on a tag in the sidebar's **Tags** section.
  Choosing a tag every item already has takes it off. Click a tag in the
  sidebar to see its items. Windows has no tags of its own, so each tag is a
  folder of shortcuts in the mod's own storage folder, which Windhawk
  deletes with the mod. Each Windows account has its own tags, but other
  accounts on the PC can open that folder, so tags aren't private. A tag
  doesn't follow an item that is moved or renamed afterwards. If you use the
  separate Explorer Tags mod, turn it off, since both add a Tags submenu.
- **Blue folders** - Windows' yellow folder icon is replaced by a blue folder
  in the Finder's style, drawn by the mod (no icon pack needed). Desktop,
  Documents, Downloads, Music, Pictures and Videos get the blue folder with
  their symbol, zip files a white page with a zipper, and folders show as
  plain folders, without a picture of their contents. Every folder is blue
  in the List view; in the Icons view, a folder that has items keeps
  Windows' own folder. For the whole set of Mac icons there too, use the
  [Resource Redirect](https://windhawk.net/mods/icon-resource-redirect) mod
  with a macOS icon theme instead. The folders are blue on the desktop too,
  since it's part of File Explorer. Windows keeps icons in a cache, so some
  folders may only change after File Explorer restarts; if blue folders stay
  after the mod is turned off, restart File Explorer (or sign out and back
  in). Turn off icon theme mods (such as Resource Redirect) to see the mod's
  folders, since they replace the same icon.
- **Rounded selections**, Finder row spacing, and two-finger touchpad swipes
  for back and forward.

## How it differs from other mods

MacOS Finder Explorer is part of a series of mods by Thiago Silva that
rebuild macOS tools on Windows, with Mac OS 27 Finder Bar, Siri Plus
Launchpad and MacOS Widgets. It isn't a theme: it rebuilds the
Finder's layout and tools inside File Explorer, with nothing to set up. Code
from other mods was a starting point, adapted to work as part of the Finder
rather than as those mods do:

- **Explorer New Look** (DanRotaru), the base: it restyles File Explorer,
  with settings and themes. This mod replaces the window's layout with the
  Finder's: the traffic-light buttons, the Finder toolbar and its four views,
  the folder's name in place of a single tab, the path bar, the Finder status
  bar with the icon size slider, the Finder sidebar with Cloud Storage and
  Tags, spring-loaded folders, eject buttons and the Finder shortcuts.
- **Quick Look** (David Ravelo): the same way of finding Windows' preview
  handlers, in the Finder's Quick Look window, centered over the window,
  following the arrow keys, with text, pictures, a details card and Open
  with.
- **Explorer Tags** (buedgik): tags are shortcut folders here too, as the
  Finder's seven colors, in the sidebar, on the toolbar's Tags button and by
  drag and drop.
- **Explorer Touchpad Swipe Navigation** (Megz): two-finger swipes for back
  and forward, as on a Mac's trackpad.

Turning off Quick Look and Explorer Tags is only needed because both would
add the same shortcut or menu.

## Finder shortcuts

| Shortcut | Action |
| --- | --- |
| **Ctrl+Shift+G**, **Ctrl+L**, **Alt+D**, **F4** | Go to Folder (with path completion, `~` for your user folder) |
| **Ctrl+F**, **Ctrl+E**, **F3** | Search |
| **Ctrl+Shift+.** | Show or hide hidden items |
| **Ctrl+Shift+H**, **D**, **O**, **L** | Open your user folder, Desktop, Documents, Downloads |
| **Ctrl+[**, **Ctrl+]** | Back, forward |
| **Ctrl+I** | Properties (the Finder's Get Info) |
| **Ctrl+B** | Show or hide the sidebar |
| **Space** | Quick Look (Space or Esc closes it) |

All of File Explorer's own shortcuts, menus and the right-click menu keep
working.

## Credits

This mod is licensed under the GPL-3.0. It includes code from these mods,
used under their MIT licenses:

- **[Explorer New Look](https://windhawk.net/mods/explorer-new-look)** by
  **DanRotaru** ([GitHub](https://github.com/DanRotaru)): the base of this mod,
  through Explorer Finder Look (by Thiago Silva).
- **Quick Look** by **David Ravelo** ([GitHub](https://github.com/DavidRaveloU)):
  how Quick Look finds and starts Windows' preview handlers.
- **Explorer Tags** by **buedgik** ([GitHub](https://github.com/buedgik)): the
  tag shortcut folders and the right-click Tags submenu.

It also follows, under the same GPL-3.0 license, the
**[Resource Redirect](https://windhawk.net/mods/icon-resource-redirect)** mod
by **m417z** ([GitHub](https://github.com/m417z)) for showing folders without
thumbnails of their contents.

---

# MacOS Finder Explorer (Português)

Transforma o **Explorador de Arquivos do Windows 11** no **Finder do macOS**, o
mais fiel que o Explorador permite, sem perder nenhuma ferramenta dele. Não há
nada para configurar: o mod não tem configurações, e o claro e o escuro seguem
o Windows.

> Feito a partir do **Explorer Finder Look** (de Thiago Silva), que se baseia no
> **[Explorer New Look](https://windhawk.net/mods/explorer-new-look)** de
> **DanRotaru** (licença MIT). As pré-visualizações do Quick Look seguem o
> mod **Quick Look** de **David Ravelo** (licença MIT), e as etiquetas seguem
> o mod **Explorer Tags** de **buedgik** (licença MIT).

Entre no servidor do Discord **Windhawk Mods by Thiago**: https://discord.gg/RVXwxDtMPS

## Como ele fica

![Visualização em Lista](https://raw.githubusercontent.com/brideinflame-rgb/MacOS-Finder-Explorer/main/previews/list.png)

![Quick Look](https://raw.githubusercontent.com/brideinflame-rgb/MacOS-Finder-Explorer/main/previews/quick-look.png)

![Pasta de uma etiqueta](https://raw.githubusercontent.com/brideinflame-rgb/MacOS-Finder-Explorer/main/previews/tags.png)

- **Barra lateral do Finder** - de altura inteira, com **Favoritos** (Acesso
  rápido, Recentes, Aplicativos e suas pastas fixadas), **Armazenamento em
  nuvem** (OneDrive) e **Locais** (Este Computador, sua pasta de usuário e as
  unidades), e depois **Etiquetas**. Arraste um favorito para reordenar, solte arquivos em um favorito
  para mover ou copiar para lá; segure os arquivos sobre um favorito e a pasta
  dele abre (pastas de abertura automática). Recolha pelo botão da barra ou
  com **Ctrl+B**.
- **Botão de ejetar** - pendrives, cartões SD e discos têm um botão de ejetar
  ao lado do nome em Locais, como no Finder.
- **Botões de janela do macOS** - fechar, minimizar e maximizar como círculos
  vermelho, amarelo e verde no canto superior esquerdo.
- **Barra de ferramentas do Finder** - as visualizações (**Ícones**,
  **Lista**, **Colunas**, **Galeria**), **Agrupar / Ordenar**,
  **Compartilhar**, **Etiquetas**, **Mais** e **Buscar**.
  - O Explorador não tem colunas nem galeria: **Colunas** usa o modo *Lista*
    e **Galeria** usa *Ícones extra grandes*.
- **Uma aba, sem barra de abas** - com uma só aba, o nome da pasta aparece no
  lugar dela. Clique para ver o caminho, arraste para mover a janela, clique
  duas vezes para maximizar. O ícone da pasta aparece antes do nome. O
  menu do caminho também tem **Adicionar aos Favoritos** (ou **Remover dos
  Favoritos**). Com duas abas ou mais, as abas voltam.
- **Barra de caminho** - a pasta em que você está e todas as pastas acima
  dela, na parte de baixo da janela. Clique em uma pasta para ir até ela,
  clique com o botão do meio para abrir em uma nova janela, e com o direito
  para ver o menu dela.
- **Rodapé do Finder** - `18 itens, 274,2 GB disponíveis`, o tamanho da
  seleção (pastas incluídas) e um **controle de tamanho dos ícones**.
- **Quick Look** - selecione um arquivo e aperte **Espaço**: ele abre numa
  janela no meio do Explorador. Imagens aparecem como imagem, PDF e arquivos
  do Office pela pré-visualização do próprio Windows, arquivos de texto como
  texto, e o resto (pastas também) como um cartão com ícone, tipo, tamanho e
  data. As setas passam para o próximo arquivo, **Abrir com** abre o arquivo,
  clique duas vezes no topo para tela cheia, e **Espaço** ou **Esc** fecham.
  Se você usa o mod Quick Look separado, desative-o, porque os dois usam o
  Espaço.
- **Etiquetas coloridas** - as sete cores do Finder (Vermelho, Laranja,
  Amarelo, Verde, Azul, Roxo, Cinza). Marque os itens selecionados pelo botão
  **Etiquetas** da barra, pelo submenu **Etiquetas** do menu clássico do botão
  direito (Mostrar mais opções), ou soltando os itens numa etiqueta da seção
  **Etiquetas** da barra lateral. Escolher uma etiqueta que todos os itens já
  têm tira a etiqueta. Clique numa etiqueta da barra lateral para ver os itens
  dela. O Windows não tem etiquetas próprias, então cada etiqueta é uma pasta
  de atalhos na pasta do próprio mod no Windhawk, que o Windhawk apaga junto
  com o mod. Cada conta do Windows tem as suas etiquetas, mas outras contas do
  PC podem abrir essa pasta, então as etiquetas não são privadas. A etiqueta
  não acompanha um item movido ou renomeado depois. Se você usa o mod Explorer
  Tags separado, desative-o, porque os dois põem um submenu Etiquetas.
- **Pastas azuis** - o ícone amarelo de pasta do Windows vira uma pasta azul
  no estilo do Finder, desenhada pelo próprio mod (sem pacote de ícones).
  Mesa, Documentos, Downloads, Músicas, Imagens e Vídeos ganham a pasta azul
  com o símbolo delas, os arquivos zip uma folha branca com zíper, e as pastas
  aparecem lisas, sem a miniatura do que têm dentro. Todas as pastas ficam
  azuis na visualização em Lista; na visualização em Ícones, uma pasta com
  itens continua com a pasta do Windows. Para ter todos os ícones do Mac
  também ali, use o mod
  [Resource Redirect](https://windhawk.net/mods/icon-resource-redirect) com
  um tema de ícones do macOS no lugar. As pastas ficam azuis também na Área
  de Trabalho, porque ela faz parte do Explorador. O Windows guarda os ícones
  em cache, então algumas pastas podem mudar só depois de reiniciar o
  Explorador; se pastas azuis continuarem depois de desligar o mod, reinicie
  o Explorador (ou saia e entre de novo na sua conta). Desative mods de tema
  de ícones (como o Resource Redirect) para ver as pastas do mod, porque eles
  trocam o mesmo ícone.
- **Seleções arredondadas**, espaçamento de linhas do Finder e gestos de dois
  dedos no touchpad para voltar e avançar.

## Como ele difere de outros mods

O MacOS Finder Explorer faz parte de uma série de mods de Thiago Silva que
recriam as ferramentas do macOS no Windows, com o Mac OS 27 Finder Bar, o
Siri Plus Launchpad e o MacOS Widgets. Ele não é um tema: recria o layout e
as ferramentas do Finder dentro do Explorador, sem nada para configurar. O
código de outros mods foi ponto de partida, adaptado para funcionar como
parte do Finder, e não como nesses mods:

- **Explorer New Look** (DanRotaru), a base: ele muda o visual do
  Explorador, com configurações e temas. Este mod troca o layout da janela
  pelo do Finder: os botões coloridos, a barra de ferramentas do Finder e
  suas quatro visualizações, o nome da pasta no lugar de uma aba única, a
  barra de caminho, o rodapé do Finder com o controle de tamanho dos ícones,
  a barra lateral do Finder com Nuvem e Etiquetas, pastas que abrem ao
  segurar um arquivo, botões de ejetar e os atalhos do Finder.
- **Quick Look** (David Ravelo): o mesmo jeito de achar as pré-visualizações
  do Windows, na janela do Quick Look do Finder, no centro da janela,
  seguindo as setas, com texto, imagens, um cartão de detalhes e Abrir com.
- **Explorer Tags** (buedgik): aqui as etiquetas também são pastas de
  atalhos, nas sete cores do Finder, na barra lateral, no botão Etiquetas da
  barra e arrastando.
- **Explorer Touchpad Swipe Navigation** (Megz): gestos de dois dedos para
  voltar e avançar, como no trackpad do Mac.

Desativar o Quick Look e o Explorer Tags só é preciso porque os dois
poriam o mesmo atalho ou menu.

## Atalhos do Finder

| Atalho | Ação |
| --- | --- |
| **Ctrl+Shift+G**, **Ctrl+L**, **Alt+D**, **F4** | Ir para a pasta (com autocompletar, `~` para sua pasta de usuário) |
| **Ctrl+F**, **Ctrl+E**, **F3** | Buscar |
| **Ctrl+Shift+.** | Mostrar ou ocultar itens ocultos |
| **Ctrl+Shift+H**, **D**, **O**, **L** | Abrir sua pasta de usuário, Área de Trabalho, Documentos, Downloads |
| **Ctrl+[**, **Ctrl+]** | Voltar, avançar |
| **Ctrl+I** | Propriedades (o "Obter Informações" do Finder) |
| **Ctrl+B** | Mostrar ou ocultar a barra lateral |
| **Espaço** | Quick Look (Espaço ou Esc fecham) |

Todos os atalhos, menus e o menu do botão direito do Explorador continuam
funcionando.

## Créditos

Este mod usa a licença GPL-3.0. Ele inclui código destes mods, usado sob as
licenças MIT deles:

- **[Explorer New Look](https://windhawk.net/mods/explorer-new-look)** de
  **DanRotaru** ([GitHub](https://github.com/DanRotaru)): a base deste mod,
  por meio do Explorer Finder Look (de Thiago Silva).
- **Quick Look** de **David Ravelo** ([GitHub](https://github.com/DavidRaveloU)):
  como o Quick Look encontra e inicia as pré-visualizações do Windows.
- **Explorer Tags** de **buedgik** ([GitHub](https://github.com/buedgik)): as
  pastas de atalhos das etiquetas e o submenu Etiquetas do botão direito.

Ele também segue, sob a mesma licença GPL-3.0, o mod
**[Resource Redirect](https://windhawk.net/mods/icon-resource-redirect)** de
**m417z** ([GitHub](https://github.com/m417z)) para mostrar as pastas sem a
miniatura do que têm dentro.

---

## Install

Until it's in [Windhawk](https://windhawk.net)'s mod list, open Windhawk,
choose **Create a new mod**, paste the contents of
`macos-finder-explorer.wh.cpp`, and choose **Compile Mod**.

Licensed under the [GPL-3.0](LICENSE).
