<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Uma pequena ferramenta para Windows que dá ao Codex, Grok Bot, Obsidian e Telegram o mesmo visual de vidro líquido (<code>v3.3.49</code>)</strong><br/>
  Autor <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md"><strong>Português (BR)</strong></a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ Baixar LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49">Página da versão v3.3.49</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Gratuito apenas para uso pessoal. É proibido qualquer uso comercial.**
>
> A [licença](./LICENSE) proíbe o uso comercial direto ou indireto, incluindo uso interno em empresas, serviços pagos, inclusão em pacotes comerciais e revenda.
>
> Estas condições se aplicam ao novo material publicado sob esta licença. A versão v3.3.48 mantém a [licença MIT original](./notices/MIT-LiquidGlass.txt). Os direitos já concedidos continuam válidos.

## Novidades da versão v3.3.49

- **Menos trabalho para desenhar o grafo.** Quando as áreas de desenho da janela principal do Codex e do visualizador à direita estão alinhadas e nenhum nó está destacado, o aplicativo faz menos cópias da camada inteira do grafo animado.
- **Posições sincronizadas.** Os dois painéis compartilham as coordenadas dos nós, o que reduz as notificações duplicadas. Corrigimos um problema que fazia os nós voltarem à posição anterior quando o ponteiro entrava pela primeira vez no visualizador após o movimento do grafo.
- **Mesmo visual e mesmos controles.** Mantivemos os nós, as conexões, o destaque ao passar o ponteiro, o arraste e os modos claro, escuro e do sistema. Nos testes isolados, as 72 imagens comparadas coincidiram com as referências. O desempenho varia conforme o dispositivo e a carga de trabalho.

<details>
<summary>Verificar o download da v3.3.49</summary>

- [Baixar esta versão · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/LiguidGlass.exe) · 2.718.208 bytes
- SHA-256 `2EDB52D40D14E62DA2C94E7BB7864AC63ADCFF9CAC56A5FCC07C4A976553DFEC`
- [Manifesto de atualização](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/latest.json)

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


### Observações

- Na primeira conexão, o BigBBoy Liquid Glass pode reiniciar o Codex e o Grok Bot, então salve seu trabalho antes.
- O menu da bandeja está disponível apenas em chinês simplificado por enquanto.
- Este repositório oferece apenas o programa compilado e não contém código-fonte.

---

## Recursos e como usar

### 1. Codex e o navegador integrado

Aplica um estilo uniforme de vidro líquido à janela principal do Codex e ao navegador integrado, com o grafo do Obsidian ao fundo.

### 2. Grok Bot

Muda a barra lateral, os balões, a barra de entrada e a barra de título para a mesma paleta de vidro.

### 3. Obsidian

Adiciona os estilos de vidro e um plugin complementar de ponte do grafo aos cofres autorizados, sem alterar suas notas.

### 4. Telegram

Cria um tema combinando para o Telegram na mesma paleta de vidro, mantendo um fundo de conversa simples.

### 5. Claro e escuro

Escolha claro, escuro ou seguir o Windows em Aparência, e os aplicativos mudam juntos.

### 6. Atualização com um clique

Escolha Verificar atualizações na bandeja. Após confirmar, ele baixa, verifica, substitui e reinicia automaticamente.

---

## Referência rápida

| Objetivo | Como fazer |
| --- | --- |
| Iniciar | Clique duas vezes em `LiguidGlass.exe`; ele fica na bandeja do sistema |
| Ver o status da conexão | Abra o menu da bandeja: ● conectado, ○ desconectado |
| Alternar entre claro e escuro | Menu da bandeja → 外观 (Aparência) |
| Encontrar o tema do Telegram | Menu da bandeja → Telegram |
| Atualizar para uma nova versão | Menu da bandeja → 检查更新 (Verificar atualizações) |
| Sair | Menu da bandeja → 退出 (Sair) |

---

## Instalação e primeiros passos

### Opção 1: baixar e executar

1. Baixe `LiguidGlass.exe` em [GitHub Releases](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49).
2. Coloque-o em uma pasta fixa e clique duas vezes.
3. Selecione os aplicativos e autorize apenas os cofres do Obsidian em que confia. Aplique o tema no Telegram antes de confirmar.

### Opção 2: atualização com um clique para quem já usa

Se você já usa o BigBBoy Liquid Glass, basta escolher 检查更新 (Verificar atualizações) no menu da bandeja.

### Primeiros passos

1. **Confira as conexões**: abra o menu da bandeja e veja se há ● ao lado de cada aplicativo.
2. **Escolha o visual**: claro, escuro ou sistema em Aparência.
3. **Aplique o tema do Telegram**: localize o arquivo pela bandeja e abra e aplique no Telegram.

---

## Licença

[BigBBoy Personal Non-Commercial License 1.0](./LICENSE)

Codex, Grok Bot, Obsidian e Telegram pertencem aos seus respectivos donos, e esta ferramenta não é afiliada a eles.
