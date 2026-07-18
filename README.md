# Cotation-App

## Sobre o Projeto

O Cotation-App é uma aplicação web desenvolvida para monitorar cotações de criptomoedas em tempo real, utilizando a API da Binance. O objetivo principal é fornecer aos usuários uma ferramenta interativa para selecionar ativos e visualizar suas informações de preço atualizadas, incluindo o último preço, melhor oferta de compra (bid), melhor oferta de venda (ask) e a variação percentual. A aplicação demonstra o uso de WebSockets para comunicação em tempo real e a gestão de estado global com React Context.

## Funcionalidades

*   **Seleção de Símbolos:** Os usuários podem buscar e selecionar pares de negociação (símbolos) disponíveis na Binance.
*   **Monitoramento em Tempo Real:** Exibição de cotações de criptomoedas em tempo real através de WebSockets.
*   **Informações Detalhadas:** Para cada símbolo selecionado, são apresentados o último preço, o melhor preço de compra (bid), o melhor preço de venda (ask) e a variação percentual.
*   **Lista de Observação Personalizável:** Capacidade de adicionar e remover símbolos da lista de monitoramento.
*   **Interface Intuitiva:** Desenvolvido com Material-UI para uma experiência de usuário moderna e responsiva.

## Tecnologias Utilizadas

O projeto foi construído com as seguintes tecnologias:

*   **React:** Biblioteca JavaScript para construção de interfaces de usuário.
*   **TypeScript:** Superset do JavaScript que adiciona tipagem estática, melhorando a robustez e manutenibilidade do código.
*   **Material-UI (MUI):** Biblioteca de componentes React que implementa o Material Design do Google, utilizada para estilização e componentes de UI.
*   **Axios:** Cliente HTTP baseado em Promises para fazer requisições à API da Binance.
*   **WebSockets:** Protocolo de comunicação que permite uma conexão persistente entre cliente e servidor para troca de dados em tempo real.
*   **React Context API:** Utilizada para gerenciar o estado global da lista de símbolos selecionados.

## Como Rodar o Projeto

Para configurar e executar o Cotation-App em seu ambiente de desenvolvimento, siga os passos abaixo:

### Pré-requisitos

*   Node.js e npm (ou Yarn) instalados.

### Instalação e Execução

1.  Clone o repositório do projeto:
    ```bash
    git clone [URL_DO_REPOSITORIO]
    cd cotation-app
    ```
2.  Instale as dependências:
    ```bash
    npm install
    # ou yarn install
    ```
3.  Inicie o aplicativo:
    ```bash
    npm start
    # ou yarn start
    ```
    O aplicativo será iniciado em `http://localhost:3000` (ou outra porta disponível).

## Estrutura do Projeto

*   `src/App.tsx`: Componente principal da aplicação, responsável por orquestrar os outros componentes e o provedor de contexto.
*   `src/components/SymbolSelector.tsx`: Componente para buscar e selecionar os símbolos de criptomoedas disponíveis na Binance.
*   `src/components/PriceList.tsx`: Componente que exibe a lista de cotações em tempo real para os símbolos selecionados.
*   `src/contexts/SymbolsContext.tsx`: Contexto React para gerenciar o estado global dos símbolos que estão sendo monitorados.
*   `src/hooks/useWebSocket.ts`: Hook personalizado para gerenciar a conexão WebSocket e o recebimento de mensagens.

## Referências

*   [Binance API Documentation](https://binance-docs.github.io/apidocs/spot/en/#websocket-market-streams)
*   [React Documentation](https://react.dev/)
*   [Material-UI Documentation](https://mui.com/)

---
