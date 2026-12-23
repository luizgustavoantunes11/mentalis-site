# Mentalis — site

Site institucional da Mentalis e demonstração do Agente SDR.

## Arquivos

- `index.html` — página inicial (arquivo único gerado a partir do código-fonte do site).
- `agente.html` — demonstração interativa do agente SDR. As empresas, pessoas e
  números exibidos são fictícios. O cenário pode ser montado por IA ao vivo apenas
  quando a página roda dentro do claude.ai; fora dele, a demonstração usa o
  gerador de cenário fictício embutido na própria página.

## Contato

Os botões de contato apontam para o WhatsApp oficial da Mentalis. Ao trocar o
número, atualize os dois arquivos (`index.html` e `agente.html`).

## Manutenção

O `index.html` atual é um pacote gerado (bundle), não o código-fonte organizado.
Para facilitar futuras alterações, vale versionar também o código-fonte do site
neste repositório e gerar o `index.html` a partir dele.
