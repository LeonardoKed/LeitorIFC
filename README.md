# Leitor IFC

Visualizador IFC no navegador, com processamento local de arquivos e suporte offline após a preparação inicial.

## Requisitos

- Node.js 20.19+ ou 22.12+
- Navegador moderno com WebGL e WebAssembly

## Desenvolvimento

```powershell
npm install
npm run dev
```

Abra o endereço mostrado no terminal. A versão de desenvolvimento não instala o cache offline.

## Versão de produção e uso offline

```powershell
npm install
npm run build
npm run preview
```

Abra o endereço mostrado, mantenha a página aberta até aparecer **Offline disponível** e recarregue uma vez enquanto estiver conectado. A partir daí o navegador pode abrir esse mesmo endereço sem internet, usando o cache. O endereço local pode ser acessado com o servidor desligado desde que o cache do navegador permaneça disponível. Para usar em outros computadores, publique o conteúdo de `dist` em um endereço HTTPS, faça o primeiro acesso em cada computador e mantenha o mesmo endereço. O navegador pode oferecer a instalação como aplicativo, conforme seu suporte a PWAs. Não abra o `index.html` diretamente por `file://`.

Use **Abrir IFC** para carregar um arquivo local. Arraste para orbitar, use a roda para aproximar, o botão direito para mover e clique em um elemento para consultar suas propriedades. O arquivo não é enviado para servidor algum.

Esta versão mostra geometria e propriedades básicas e conjuntos de propriedades comuns. O suporte pode variar conforme o arquivo IFC. Modelos grandes podem consumir bastante memória e bloquear a interface durante a leitura. O programa não salva os modelos: é necessário abri-los novamente em cada sessão.

Na árvore de estrutura, expanda pavimentos e categorias para localizar elementos. Clique no nome para selecioná-lo ou no ícone ao lado para controlar sua visibilidade. Elementos sem pavimento identificado aparecem em **Sem pavimento**.

Use a busca na árvore para filtrar por nome, categoria, pavimento ou ID IFC. Os controles de visibilidade dos grupos filtrados afetam apenas os elementos exibidos no resultado.

Em **Corte do modelo**, escolha X, Y ou Z e ajuste a posição para inspecionar o interior. Use **Inverter lado visível** para trocar o lado exibido e **Limpar** para remover o corte. Os eixos correspondem às coordenadas da cena.

Use **Ocultar grade** no painel de visualização para remover a grade do plano; clique em **Mostrar grade** para exibi-la novamente.
