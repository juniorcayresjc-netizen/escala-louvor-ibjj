# 🎵 Sistema de Escala — Ministério de Louvor (Versão Compatível)

Aplicativo web completo para gestão de escalas de músicos, cantores, sonoplastia, bloqueios de data e repertório, com **proteção por senha para edição**.

## Correções aplicadas nesta versão
- **Delegação global de eventos (`data-action`):** Todos os botões funcionam sem depender de chamadas globais `onclick`, garantindo compatibilidade total em navegadores e plataformas de hospedagem.
- **Fallback de armazenamento e caixas de diálogo:** Funciona mesmo quando o navegador restringe `localStorage`, `alert()`, `confirm()` ou `navigator.clipboard`.
- **Detecção automática de bloqueio de JavaScript:** Exibe um aviso claro no topo caso o arquivo tenha sido aberto em um visualizador restrito (como preview do WhatsApp ou gerenciador de arquivos).

## Como usar
- **Senha padrão de edição:** `louvor123` (clique em **🔒 Entrar p/ Editar** no topo).
- Para publicar online gratuitamente: envie `index.html` e `README.md` para o **GitHub** e importe na **Vercel** ou **Netlify**.