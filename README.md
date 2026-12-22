# MacOS Finder Explorer

Turns the **Windows 11 File Explorer** into the **macOS Finder**, as close as
File Explorer allows, without losing any of its tools. It's ready to use, and
light and dark follow Windows. The few settings turn off the **color tags** and
**Quick Look** (both on by default) and choose the **language** of the mod's
text, which follows Windows by default: English, Portuguese, Spanish, French,
German, Italian, Russian, Turkish, Polish, Japanese, Korean, and Simplified and
Traditional Chinese (other languages show it in English).

> This mod started from
> **[Explorer New Look](https://windhawk.net/mods/explorer-new-look)**, created
> by **[DanRotaru](https://dan13.me)** (MIT license), through **Explorer Finder
> Look** (by Thiago Silva). Quick Look's preview handlers follow the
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
  its place. Click it for the folder's path, double-click it to maximize, and
  drag the empty part of the row to move the window. The folder's icon shows
  before the name. The path menu also has **Add to Favorites** (or **Remove from
  Favorites**). With two or more tabs, the tabs come back.
- **Path bar** - the folder you're in and every folder above it, at the
  bottom of the window. Click a folder to go there, middle-click to open it
  in a new window, right-click for its menu.
- **Finder status bar** - `18 items, 274.2 GB available`, the size of the
  selection (folders included), and an **icon size slider**.
- **Quick Look** - select a file and press **Space**: it opens in a window over
  the middle of File Explorer. Pictures show as pictures, PDF and Office files
  through Windows' own preview, text files as text, and anything else (folders
  too) as a card with its icon, kind, size and date. The arrow keys move to the
  next file, **Open with** opens it, double-click the top for full screen, and
  **Space** or **Esc** closes it. If you use the separate Quick Look mod or
  another preview tool on Space, turn one of them off (this one in the mod's
  settings).
- **Color tags** - the Finder's seven colors (Red, Orange, Yellow, Green, Blue,
  Purple, Gray). Tag the selected items with the toolbar's **Tags** button, the
  **Tags…** item of the classic right-click menu (Show more options), which
  opens the tags' menu, or by dropping them on a tag in the sidebar's **Tags**
  section. Choosing a tag every item already has takes it off. Click a tag in
  the sidebar to see its items. Windows has no tags of its own, so each tag is
  a folder of shortcuts in the mod's own storage folder, which Windhawk deletes
  with the mod. Each Windows account has its own tags, in a folder that only
  that account and the PC's administrators can open. A tag doesn't follow an
  item that is moved or renamed afterwards. If you use the separate Explorer
  Tags mod, turn one of them off, since both add Tags to that menu. Turning the
  tags off in the mod's settings hides them and keeps the ones you have.
- **Plain folders** - folders show as plain folders, like in the Finder,
  without a picture of their contents. The icons are Windows' own (see Mac
  icons below).
- **Plain column headers** - the filter arrows of the columns in List view
  aren't shown, as the Finder has none. Clicking a column sorts by it; the
  filter menu still opens at the right end of its title.
- **Rounded selections**, Finder row spacing, and two-finger touchpad swipes
  for back and forward.

## Mac icons

The mod doesn't change icons: folders, files and drives keep Windows' own.
For the Finder's icons everywhere (File Explorer, the desktop, the open and
save dialogs), install the
[Resource Redirect](https://windhawk.net/mods/icon-resource-redirect) mod
with a macOS icon theme: it replaces the icons in Windows' own files, so all
of them change together. Both mods work side by side.

## How it differs from other mods

MacOS Finder Explorer is part of a series of mods by Thiago Silva that
rebuild macOS tools on Windows, with Mac OS 27 Finder Bar, Siri Plus
Launchpad and MacOS Widgets. It isn't a theme: it rebuilds the
Finder's layout and tools inside File Explorer, ready to use. Code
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

Those two mods and this one would add the same shortcut or menu, so use one of
each: turn them off, or this mod's Quick Look or tags in its settings.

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
| **Alt+Space** | The window menu (move, size, minimize, maximize, close) |

All of File Explorer's own shortcuts, menus and the right-click menu keep
working.

## Credits

This mod is licensed under the GPL-3.0. It includes code from these mods,
used under their MIT licenses:

- **[Explorer New Look](https://windhawk.net/mods/explorer-new-look)** by
  **[DanRotaru](https://dan13.me)**
  ([GitHub](https://github.com/DanRotaru)): the base of this mod,
  through Explorer Finder Look (by Thiago Silva).
- **Quick Look** by **David Ravelo** ([GitHub](https://github.com/DavidRaveloU)):
  how Quick Look finds and starts Windows' preview handlers.
- **Explorer Tags** by **buedgik** ([GitHub](https://github.com/buedgik)): the
  tag shortcut folders and Tags in the right-click menu.

It also includes code from **Explorer Touchpad Swipe Navigation** by **Megz**
([GitHub](https://github.com/mmmmegzzzzz)), under the same GPL-3.0 license: the
two-finger swipes, whose touchpad reading comes from **Three Finger Drag** by
**rodrigothomazi**.

It also follows, under the same GPL-3.0 license, the
**[Resource Redirect](https://windhawk.net/mods/icon-resource-redirect)** mod
by **m417z** ([GitHub](https://github.com/m417z)) for showing folders without
thumbnails of their contents.

---

# MacOS Finder Explorer (Português)

Transforma o **Explorador de Arquivos do Windows 11** no **Finder do macOS**, o
mais fiel que o Explorador permite, sem perder nenhuma ferramenta dele. Vem
pronto para usar, e o claro e o escuro seguem o Windows. As poucas
configurações desligam as **etiquetas coloridas** e o **Quick Look** (os dois
vêm ligados) e escolhem o **idioma** dos textos do mod, que por padrão segue o
Windows: inglês, português, espanhol, francês, alemão, italiano, russo, turco,
polonês, japonês, coreano e chinês simplificado e tradicional (nos outros
idiomas, aparecem em inglês).

> Este mod começou a partir do
> **[Explorer New Look](https://windhawk.net/mods/explorer-new-look)**, criado
> por **[DanRotaru](https://dan13.me)** (licença MIT), por meio do **Explorer
> Finder Look** (de Thiago Silva). As pré-visualizações do Quick Look seguem o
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
  lugar dela. Clique para ver o caminho, clique duas vezes para maximizar e
  arraste a parte vazia da linha para mover a janela. O ícone da pasta aparece
  antes do nome. O menu do caminho também tem **Adicionar aos Favoritos** (ou **Remover dos
  Favoritos**). Com duas abas ou mais, as abas voltam.
- **Barra de caminho** - a pasta em que você está e todas as pastas acima
  dela, na parte de baixo da janela. Clique em uma pasta para ir até ela,
  clique com o botão do meio para abrir em uma nova janela, e com o direito
  para ver o menu dela.
- **Rodapé do Finder** - `18 itens, 274,2 GB disponíveis`, o tamanho da
  seleção (pastas incluídas) e um **controle de tamanho dos ícones**.
- **Quick Look** - selecione um arquivo e aperte **Espaço**: ele abre numa
  janela no meio do Explorador. Imagens aparecem como imagem, PDF e arquivos do
  Office pela pré-visualização do próprio Windows, arquivos de texto como
  texto, e o resto (pastas também) como um cartão com ícone, tipo, tamanho e
  data. As setas passam para o próximo arquivo, **Abrir com** abre o arquivo,
  clique duas vezes no topo para tela cheia, e **Espaço** ou **Esc** fecham. Se
  você usa o mod Quick Look separado ou outro programa de prévia no Espaço,
  desligue um deles (este, nas configurações do mod).
- **Etiquetas coloridas** - as sete cores do Finder (Vermelho, Laranja,
  Amarelo, Verde, Azul, Roxo, Cinza). Marque os itens selecionados pelo botão
  **Etiquetas** da barra, pelo item **Etiquetas…** do menu clássico do botão
  direito (Mostrar mais opções), que abre o menu das etiquetas, ou soltando os
  itens numa etiqueta da seção **Etiquetas** da barra lateral. Escolher uma
  etiqueta que todos os itens já têm tira a etiqueta. Clique numa etiqueta da
  barra lateral para ver os itens dela. O Windows não tem etiquetas próprias,
  então cada etiqueta é uma pasta de atalhos na pasta do próprio mod no
  Windhawk, que o Windhawk apaga junto com o mod. Cada conta do Windows tem as
  suas etiquetas, numa pasta que só ela e os administradores do PC podem
  abrir. A etiqueta não acompanha um item movido ou
  renomeado depois. Se você usa o mod Explorer Tags separado, desligue um dos
  dois, porque ambos põem Etiquetas nesse menu. Desligar as etiquetas nas
  configurações do mod só as esconde: as que você tem ficam guardadas.
- **Pastas simples** - as pastas aparecem lisas, como no Finder, sem a
  miniatura do que têm dentro. Os ícones são os do Windows (veja Ícones do Mac
  abaixo).
- **Títulos de coluna simples** - as setas de filtro das colunas da
  visualização Lista não aparecem, porque o Finder não as tem. Clicar numa
  coluna ordena por ela; o menu de filtro ainda abre na ponta direita do
  título.
- **Seleções arredondadas**, espaçamento de linhas do Finder e gestos de dois
  dedos no touchpad para voltar e avançar.

## Ícones do Mac

O mod não troca ícones: pastas, arquivos e unidades ficam com os do Windows.
Para ter os ícones do Finder em todo lugar (Explorador, Área de Trabalho e as
janelas de abrir e salvar), instale o mod
[Resource Redirect](https://windhawk.net/mods/icon-resource-redirect) com um
tema de ícones do macOS: ele troca os ícones nos próprios arquivos do
Windows, então todos mudam juntos. Os dois mods funcionam lado a lado.

## Como ele difere de outros mods

O MacOS Finder Explorer faz parte de uma série de mods de Thiago Silva que
recriam as ferramentas do macOS no Windows, com o Mac OS 27 Finder Bar, o
Siri Plus Launchpad e o MacOS Widgets. Ele não é um tema: recria o layout e
as ferramentas do Finder dentro do Explorador, pronto para usar. O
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

Esses dois mods e este poriam o mesmo atalho ou menu, então use um de cada:
desative-os, ou desligue o Quick Look ou as etiquetas nas configurações deste
mod.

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
| **Alt+Espaço** | Menu da janela (mover, tamanho, minimizar, maximizar, fechar) |

Todos os atalhos, menus e o menu do botão direito do Explorador continuam
funcionando.

## Créditos

Este mod usa a licença GPL-3.0. Ele inclui código destes mods, usado sob as
licenças MIT deles:

- **[Explorer New Look](https://windhawk.net/mods/explorer-new-look)** de
  **[DanRotaru](https://dan13.me)**
  ([GitHub](https://github.com/DanRotaru)): a base deste mod,
  por meio do Explorer Finder Look (de Thiago Silva).
- **Quick Look** de **David Ravelo** ([GitHub](https://github.com/DavidRaveloU)):
  como o Quick Look encontra e inicia as pré-visualizações do Windows.
- **Explorer Tags** de **buedgik** ([GitHub](https://github.com/buedgik)): as
  pastas de atalhos das etiquetas e Etiquetas no menu do botão direito.

Ele também inclui código do **Explorer Touchpad Swipe Navigation** de **Megz**
([GitHub](https://github.com/mmmmegzzzzz)), sob a mesma licença GPL-3.0: os
gestos de dois dedos, cuja leitura do touchpad vem do **Three Finger Drag** de
**rodrigothomazi**.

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
