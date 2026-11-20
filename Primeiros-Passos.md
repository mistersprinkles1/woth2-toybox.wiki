[English](Getting-Started) · [Deutsch](Getting-Started-de) · [Español (España)](Getting-Started-es) · [Español (Latinoamérica)](Getting-Started-la) · [Français](Getting-Started-fr) · [Italiano](Getting-Started-it) · [Polski](Getting-Started-pl) · **Português (Brasil)** · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · [繁體中文](Getting-Started-zht)

# Primeiros passos

## Baixar

Pegue o **WOTH2-Toybox-<version>-windows-x86_64.zip** mais novo na [página de Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest). Tem uns 160 MB e é grátis. Funciona no Windows 10 e 11. No Linux, pegue o **WOTH2-Toybox-<version>-linux-x86_64.tar.gz** na mesma página.

Não tem PC ou joga no console? Use o site: [woth2toybox.com](https://woth2toybox.com). Veja [Site e consoles](Site-e-Consoles).

## Instalar

1. Clique com o botão direito no zip › **Extrair tudo**.
2. Abra a pasta e clique duas vezes em **WOTH2 Toybox**.
3. Uma janela pergunta **Instalar o Toybox?**
   - **INSTALAR** coloca ele no menu Iniciar e na Área de Trabalho, como qualquer outro programa. Leva alguns segundos e o Toybox abre de novo. Depois disso você pode apagar a pasta que baixou.
   - **AGORA NÃO** roda da pasta desta vez e pergunta de novo na próxima.
   - **DEIXAR AQUI** roda da pasta e nunca mais pergunta.

Desinstale quando quiser em **Configurações do Windows › Aplicativos › Aplicativos instalados**. Suas anotações e ajustes ficam do mesmo jeito.

Ele roda com o Controle Inteligente de Aplicativos do Windows 11 ligado. Os únicos programas no zip são os arquivos oficiais do Godot e do Node.js, os dois assinados por quem fez. Todo o resto são dados.

**Linux:** descompacte o arquivo e abra o **WOTH2 Toybox**. Não tem a janela de instalar. Ele roda da pasta onde você descompactou.

## Primeira vez

**1. O aviso.** Um aviso grande diz que o Toybox é uma ferramenta não oficial feita por fã. Clique em **ENTENDI**. Ele aparece toda vez que abre, até você marcar **Não mostrar de novo**. Dá para trazer de volta em **Ajustes › MOSTRAR O AVISO DE NOVO**. **ENTRE NO DISCORD** no aviso abre o Discord do Toybox no seu navegador. O aviso continua aberto.

![Aviso inicial](images/notice.png)

**2. Achando seu save.** O Toybox acha seu save do Way of the Hunter 2 sozinho, em:

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

Se mais de uma conta da Steam joga no PC, ele usa o save da conta que está logada na Steam agora.

Se não achar nenhum save, aparece **Nenhum save encontrado** com três botões:
- **ESCOLHER MEU ARQUIVO DE SAVE…** escolha um save de outro lugar (.nrgs ou .bak).
- **JOGO NO CONSOLE** use sem save: o mapa completo, todos os rebanhos e locais de necessidade, suas anotações e a enciclopédia.
- **TENTAR DE NOVO** procura de novo.

**3. Achando o jogo.** O Toybox lê os mapas e a enciclopédia dos próprios arquivos do jogo, então ele procura o jogo nas suas bibliotecas da Steam. Se não achar, aparece **Onde está o jogo?** Clique em **ENCONTRAR A PASTA DO JOGO** e escolha a pasta chamada "Way of the Hunter 2". Para ver onde ela fica: na Steam, clique com o botão direito no jogo › Gerenciar › Ver arquivos locais.

**4. Primeira vez em cada mapa.** Na primeira vez que você abre um mapa, aparece *Primeira vez em Nova Laurentia: lendo os arquivos do jogo* com uma barra de carregamento. Isso só acontece uma vez. Depois de uma atualização do jogo pode acontecer de novo.

**5. Janelas de uma vez só.** Pode aparecer uma janela com as novidades e outra chamada **Ajude a melhorar a pontuação dos troféus**, que pergunta se você quer compartilhar seus abates. Veja [Ajustes](Ajustes#ajude-a-melhorar-a-pontuação-dos-troféus).

## A tela

A barra de cima está em todas as páginas:

| Botão | O que faz |
|---|---|
| **MAPA** | O mapa de caça. Veja [Mapa](Mapa). |
| **ESTATÍSTICAS** | Seu registro de caça em números e gráficos. Veja [Estatísticas](Estatisticas). |
| **ENCICLOPÉDIA** | O códex do jogo e mais como funcionam troféus, rebanhos e outras coisas. Veja [Enciclopédia](Enciclopedia). |
| **SAVES** | Backups e cópias de save. Veja [Saves](Gerenciar-Saves). |
| **DESAFIOS** | Desafios diários e semanais e suas recompensas. Veja [Desafios](Desafios). |
| **RANKING** | Compare sua caça com outros caçadores do Toybox. Veja [Ranking](Ranking). |
| **AJUSTES** | Todas as opções. Veja [Ajustes](Ajustes). |
| **ATUALIZAR** | Lê o save de novo (F5). Pode usar com o jogo aberto. |
| **NOVIDADES · v1.3.1** | O que mudou, versão por versão. O número é a versão que você tem. |
| **MOD DO JOGO** | Toybox Stats, o mod que coloca seu caderno de caça dentro do jogo: baixe e veja como instalar, no Windows e no Steam Deck / Linux. |
| **WIKI** | Abre esta wiki. |
| **DISCORD** | Abre o Discord do Toybox no seu navegador. |
| **FEEDBACK** | Mande um relato de bug, correção, pedido ou opinião. |
| **?** | Teclas e mouse (F1). |
| **☕** (xícara pequena, bem na direita) | Apoie o Toybox. Não libera nem compra nada. |

Com o jogo aberto, a barra de cima mostra **JOGO ABERTO · SÓ VER** em vermelho. Tudo continua funcionando. Só CARREGAR, IMPORTAR SAVE e COMEÇAR DO ZERO na página Saves esperam o jogo fechar.

## Acompanhando o jogo

Quando o jogo salva, o Toybox vê o save novo e lê sozinho (*O jogo salvou. Mostrando o save novo.*). Dá para jogar com o Toybox aberto numa segunda tela. Se preferir clicar você mesmo, ponha **Ajustes › Saves novos** em **Eu clico em ATUALIZAR**: o botão ATUALIZAR fica dourado quando tem save novo.

O jogo só grava no save quando salva, então as coletas novas aparecem depois do seu próximo save no jogo.

## Atualizações

Quando sai uma versão nova, uma janela diz **Nova versão: X**:
- **ATUALIZAR AGORA** baixa (uns 160 MB), coloca no lugar e abre o Toybox de novo. Suas anotações, ajustes e saves ficam.
- **DEPOIS** pergunta de novo na próxima vez que abrir.

No Linux a janela tem **BAIXAR** no lugar: baixe o arquivo novo e descompacte por cima do antigo. Suas anotações, ajustes e saves ficam.

Não quer esperar a próxima vez que abrir? **Ajustes › Atualizações › PROCURAR ATUALIZAÇÃO** procura na hora.

Depois da atualização, uma mensagem diz *Atualizado para X.* Se algo der errado, ela diz o motivo, e você pode baixar o zip novo em [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest) você mesmo.

Clique em **NOVIDADES** na barra de cima para ver o que mudou.

## Onde as coisas ficam

- Suas anotações, marcadores e ajustes ficam no seu PC, na pasta do próprio Toybox. Nunca vão para o save do jogo.
- As cópias feitas na página Saves vão para `%LOCALAPPDATA%\woth2-toybox\backups`.
- Quer suas anotações em outro PC ou no celular também? Ligue o [Save na nuvem](Ajustes#save-na-nuvem).
