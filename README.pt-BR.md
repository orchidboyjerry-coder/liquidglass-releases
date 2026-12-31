<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Ferramenta em Rust para aplicar o visual de vidro líquido a quatro aplicativos do Windows x64 e sincronizar o grafo do Obsidian com o Codex · <code>v3.3.50</code></strong><br/>
  Autor <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md"><strong>Português (BR)</strong></a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ Baixar LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.50">Página da versão v3.3.50</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Grátis apenas para uso pessoal. É estritamente proibida qualquer forma de uso comercial.**
>
> A [licença](./LICENSE) proíbe o uso comercial direto ou indireto, incluindo uso interno em empresas, serviços pagos, inclusão em pacotes comerciais e revenda.
>
> Estas condições se aplicam ao novo material publicado sob esta licença. A versão v3.3.48 mantém a [licença MIT original](./notices/MIT-LiquidGlass.txt). Os direitos já concedidos continuam válidos.

Gerencie o Codex, o Obsidian, o Grok Bot e o Telegram Desktop pela borboleta roxa na área de notificação. Escolha os aplicativos e cofres de confiança. O programa salva suas escolhas e retoma a conexão assim que as condições permitirem.

## Novidades da versão v3.3.50

**Movimento mais fluido do grafo e melhor sincronização entre painéis**

- **Movimento mais contínuo.** O mecanismo em Rust coordena o tempo da animação. O Codex desenha posições intermediárias entre duas leituras reais do Obsidian, reduzindo saltos e pausas no grafo de fundo.
- **Correção de travamentos ao passar o ponteiro.** As mudanças de cor e de destaque dos nós não interrompem mais a animação do grafo.
- **Painéis sincronizados.** A janela principal do Codex e o visualizador integrado à direita seguem a mesma linha do tempo. Se um deles ficar para trás, pode recuperar a posição atual de forma independente.
- **Menos trabalho repetido.** Quando a estrutura do grafo é a mesma, apenas as propriedades alteradas dos nós são transmitidas. A memória usada para identificar o nó sob o ponteiro é reaproveitada, reduzindo o processamento repetido e as alocações.
- **Visual preservado.** Todos os nós, conexões, halos, controles de arrastar, camadas de vidro, transparências e temas claro e escuro foram mantidos.

> Em um teste com monitor de 60 Hz, 153 nós e 261 conexões, nos primeiros 18 segundos foram registradas cerca de 56 atualizações de posição por segundo à esquerda e 60 à direita. Na versão v3.3.49, eram cerca de 26 de cada lado. A medição considera as posições desenhadas. O resultado varia conforme o equipamento, o tamanho do grafo e a carga dos aplicativos. Ainda podem ocorrer pausas breves.

<details>
<summary>Verificar o download da v3.3.50</summary>

- [Baixar esta versão · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.50/LiguidGlass.exe) · 2.733.056 bytes
- SHA-256 `1D79F182AEA964F655C0F0340100BDD701D879C1D1B8805B12B9AE56F20F3A16`
- [Manifesto de atualização](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/latest.json)

</details>

## Recursos e como usar

| Aplicativo | Visual e recursos |
| --- | --- |
| **Codex** | A barra lateral, as conversas e o visualizador integrado à direita usam camadas de vidro translúcido. As tabelas mantêm divisórias finas. O texto em verde, âmbar e vermelho indica aprovação, aprovação parcial e falha. |
| **Obsidian** | A área de trabalho e os painéis laterais ganham um efeito de vidro. O grafo nativo mantém os nós, as conexões, as cores e o movimento. Você autoriza cada cofre separadamente. O programa faz uma cópia dos ajustes afetados antes de ativar o plugin e os estilos. |
| **Grok Bot** | A barra de título nativa, a barra lateral, a área de digitação e os balões de conversa acompanham o tema claro ou escuro. Mensagens longas têm quebra de linha automática e blocos de código largos permitem rolagem horizontal. |
| **Telegram Desktop** | A moldura nativa da janela ganha um efeito de vidro. O fundo opaco do chat evita que o texto de outras janelas apareça. A moldura e o tema das conversas têm indicadores de estado separados. |

### Um grafo nos dois painéis

Abra a visualização de grafo em um cofre autorizado. Quando o plugin se conectar, os nós e as conexões reais aparecerão no fundo do Codex. O painel principal e as páginas compatíveis do visualizador à direita compartilham posições, destaques e linhas. Ao passar o ponteiro sobre um nó ou arrastá-lo no Codex, o nó correspondente também reage no Obsidian. O Grok Bot e o Telegram compartilham apenas o tema visual.

> O grafo pode mostrar nomes de notas. Antes de gravar ou compartilhar a tela, verifique o que está visível.

### Capturas de tela

As prévias do Grok Bot e do Codex abaixo foram renderizadas com os estilos reais da versão v3.3.44 e texto de exemplo.

<p align="center">
  <img src="./assets/demo-light.png" alt="Modo claro" width="780" /><br/>
  <sub><b>Modo claro</b> · Vidro translúcido em cinza prateado</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="Modo escuro" width="780" /><br/>
  <sub><b>Modo escuro</b> · Camadas sutis de vidro sobre um fundo escuro</sub>
</p>

## Instalação e primeiros passos

1. Instale os aplicativos de desktop que deseja usar. Salve `LiguidGlass.exe` em uma pasta fixa com permissão de gravação e mantenha o nome do arquivo. A terceira letra é um **g** minúsculo. Clique duas vezes para abrir. O menu está em chinês simplificado.
2. O programa detecta os aplicativos compatíveis. Selecione os aplicativos e cofres de confiança e escolha 保存并接入 (Salvar e conectar) ou 一键打开并美化 (Abrir e aplicar). Para mudar a seleção, use 管理接入 (Gerenciar conexões).
3. Clique com o botão direito na borboleta roxa. 一键打开全部软件 abre todos os aplicativos compatíveis instalados. Clique no nome de um aplicativo para abri-lo ou alternar para a janela dele. Em 外观, escolha claro, escuro ou seguir o Windows. 登录时启动 LiquidGlass inicia o gerenciador ao entrar no Windows.

### Conexões e atualizações

| Etapa | Como proceder |
| --- | --- |
| **Preparação** | O Codex e o Grok Bot usam uma conexão local de loopback. Autorize apenas em um computador de confiança. Se for preciso reabrir um aplicativo, salve o trabalho, aguarde 已准备好 (Pronto) e feche o aplicativo normalmente. Mantenha o gerenciador aberto. |
| **Obsidian** | Permita plugins da comunidade apenas nos cofres em que confia. Ative o plugin de integração e o trecho de CSS quando solicitado. Se necessário, reabra o cofre e exiba o grafo. |
| **Telegram Desktop** | Em 管理接入, escolha 复制并打开设置 (Copiar caminho e abrir configurações). Nas configurações de fundo das conversas do Telegram, selecione um arquivo, cole o caminho e aplique o tema. Só então confirme em 我已在客户端应用. Não envie o arquivo pelo chat. O gerenciador memoriza o vínculo e sincroniza o arquivo de tema. A aplicação do tema depende do Telegram. |
| **Reconexão** | Normalmente os aplicativos autorizados voltam a se conectar quando são abertos. Se a conexão falhar após uma atualização, salve o trabalho, feche o aplicativo normalmente e abra-o pela borboleta. Mudanças na conta, na instalação ou no atalho podem exigir nova confirmação. |
| **Atualização** | Escolha 检查更新 (Verificar atualizações) ou 更新到 v3.3.50. Confira as versões e as novidades. Somente 确认更新 inicia o download e a verificação. Use 暂不更新 ou feche a janela para manter a versão atual. As versões compatíveis podem atualizar diretamente para a mais recente. |

## Referência rápida

| Objetivo | Como fazer |
| --- | --- |
| Iniciar | Clique duas vezes em `LiguidGlass.exe`. O programa fica na bandeja do sistema. |
| Ver o status da conexão | Abra o menu da bandeja · ● conectado, ○ desconectado |
| Alternar entre claro e escuro | Menu da bandeja → 外观 (Aparência) |
| Encontrar o tema do Telegram | Menu da bandeja → Telegram |
| Atualizar para uma nova versão | Menu da bandeja → 检查更新 (Verificar atualizações) |
| Sair | Menu da bandeja → 退出 (Sair) |

## Versões anteriores

<details>
<summary>Novidades da versão v3.3.49</summary>

- **Menos trabalho para desenhar o grafo.** Quando as áreas de desenho da janela principal do Codex e do visualizador à direita estão alinhadas e nenhum nó está destacado, o aplicativo faz menos cópias da camada inteira do grafo animado.
- **Posições sincronizadas.** Os dois painéis compartilham as coordenadas dos nós, o que reduz as notificações duplicadas. Corrigimos um problema que fazia os nós voltarem à posição anterior quando o ponteiro entrava pela primeira vez no visualizador após o movimento do grafo.
- **Mesmo visual e mesmos controles.** Mantivemos os nós, as conexões, o destaque ao passar o ponteiro, o arraste e os modos claro, escuro e do sistema. Nos testes isolados, as 72 imagens comparadas coincidiram com as referências. O desempenho varia conforme o dispositivo e a carga de trabalho.

</details>

<details>
<summary>Notas da versão v3.3.48</summary>

Abra os quatro aplicativos pela bandeja do sistema ou escolha um pelo nome. Esta versão corrige a inicialização do Codex instalado pela Microsoft Store e um falso alerta de conflito no Grok Bot. O Obsidian pode abrir antes da seleção do cofre. O Telegram mostra separadamente o estado da moldura da janela e o do tema das conversas.

</details>

<details>
<summary>Notas da versão v3.3.44</summary>

**BigBBoy Liquid Glass v3.3.44** reúne quatro aplicativos em um único estilo de vidro líquido, com modos claro e escuro que mudam juntos.

### Destaques

1. **Conversas mais limpas no Grok Bot**: Melhoramos a barra de entrada e a prévia de resposta e corrigimos balões indevidos no texto e na barra lateral, além de textos longos que saíam da moldura.
2. **Tabelas do Codex mais claras**: Corrigimos tabelas com cor errada. As cores acompanham mudanças de status, facilitando distinguir aprovado, parcial e reprovado.
3. **Conexões mais estáveis**: Corrigimos a rajada de conexões curtas causada por um ciclo de detecção de páginas reiniciado cedo demais.
4. **Sincronização de tema mais suave**: Melhoramos a troca conjunta entre claro e escuro e a troca de grafo entre vários cofres do Obsidian.
5. **Atualizações mais confiáveis**: Unificamos o número da versão no aplicativo, nas propriedades do arquivo e no manifesto, e melhoramos a recuperação após falhas.

</details>

## Licença

**Grátis apenas para uso pessoal. É estritamente proibida qualquer forma de uso comercial.**

[BigBBoy · Licença de uso pessoal 1.0](./LICENSE) · [Licença anterior e direitos autorais (v3.3.48)](./notices/MIT-LiquidGlass.txt)

Este repositório distribui o programa para Windows e sua documentação. O BigBBoy Liquid Glass é uma ferramenta independente, sem vínculo com os desenvolvedores dos aplicativos compatíveis.
