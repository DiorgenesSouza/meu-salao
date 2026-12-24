# Meu Salão

Aplicativo web simples para controle diário de atendimentos de salão de beleza, feito para ser usado no celular (funciona offline com armazenamento local).

## Funcionalidades

- Cadastro de atendimentos com nome da cliente, data e valor total em reais (R$).
- Seleção múltipla de serviços (Pé, Mão, Escovinha, Progressiva, Corte de cabelo e Outros).
- Formatação e cálculo de valores no padrão brasileiro (ex.: `50,00`, `1.500`, `1.500,50`).
- Exibição da data em cada atendimento da lista.
- Resumo automático do total do dia e quantidade de atendimentos.
- Persistência dos dados no próprio aparelho usando `localStorage`.

## Como usar

1. Abra o link do aplicativo no navegador do celular.
2. Adicione à tela inicial para usar como aplicativo:
   - **Android (Chrome):** menu `⋮` → **Adicionar à tela inicial**.
   - **iPhone (Safari):** compartilhar → **Adicionar à Tela de Início**.

## Tecnologias

- HTML, CSS e JavaScript puro
- `localStorage`
- GitHub Pages
