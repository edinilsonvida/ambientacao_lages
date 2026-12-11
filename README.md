# Guia de Ambientação — IFSC Câmpus Lages

Página única (HTML estático) para recepcionar novos servidores — **TAEs e docentes** — do Instituto Federal de Santa Catarina (IFSC), Câmpus Lages. Reúne em um só lugar o que fazer nos primeiros dias, os sistemas institucionais, contatos dos setores, normas e documentos de referência.

## Como usar

Abra `ambientacao-ifsc-lages.html` em qualquer navegador. Não há build, servidor nem dependências locais; os ícones vêm do Font Awesome via CDN (sem internet, a página funciona, mas sem ícones).

Para publicar, basta hospedar o arquivo em qualquer servidor web estático (GitHub Pages, intranet, Google Sites via incorporação etc.).

## Conteúdo da página

| Seção | O que traz |
|---|---|
| Checklist de chegada | Tarefas por fase (posse, 1ª semana, 1º mês), com filtro TAE/Docente e progresso salvo no navegador (`localStorage`) |
| Programa de Ambientação | As 6 etapas do programa institucional e o PDF oficial |
| Sistemas e links | SIGRH, SouGov.br, SIGAA, SIPAC, PSAD, PETRVS, Moodle, Sistema DGP etc. |
| Portal do Servidor | Atalhos para benefícios, férias, carreira, afastamentos, normas e processos |
| Carreiras | PCCTAE (TAE) e EBTT (docente): progressão, IQ, RT, RSC |
| Direitos e deveres | Férias, licenças, atestados, estágio probatório, ética, LGPD |
| RDP | Resumo do Regulamento Didático-Pedagógico para docentes |
| Projetos | Ensino, pesquisa e extensão: normas, fluxo no SIGAA, contatos |
| PSAD e RSAD | Plano e relatório semestral docente e regras da Res. CONSUP nº 40/2023 |
| RSC e afastamentos | RSC docente e RSC-PCCTAE, licença capacitação, afastamento para pós |
| Comissões | CPPD, CIS, CDP, CPA, CISSP, colegiados |
| O câmpus | Endereço, marcos, cursos ofertados com links |
| Contatos | Tabela pesquisável com e-mail e ramal de cada setor e coordenação |
| Documentos | Biblioteca de resoluções, PDFs e leis citados no guia |
| Dúvidas frequentes e Glossário | FAQ e glossário de siglas com busca |

## Manutenção

As informações foram conferidas nas páginas oficiais do IFSC em **dezembro de 2026**. Revise periodicamente, sobretudo:

- **Contatos e responsáveis** — fonte: [Horários e contatos dos setores](https://www.ifsc.edu.br/web/campus-lages/horarios-e-contatos-dos-setores).
- **Cursos ofertados** — fonte: [Todos os cursos](https://www.ifsc.edu.br/web/campus-lages/todos-os-cursos); atualize também os números no topo da página.
- **Normas** (RDP em revisão, Res. 40/2023, RSC-PCCTAE) — fonte: [Normas institucionais](https://www.ifsc.edu.br/web/portal-do-servidor/normas-institucionais).
- **Data de atualização** no rodapé da página.

Dicas para editar:

- Novos itens do checklist precisam de um `id` único (`c28`, `c29`…). Não reaproveite nem renomeie ids existentes, senão o progresso salvo pelos usuários se perde.
- Itens exclusivos de um cargo levam `data-perfil="tae"` ou `data-perfil="doc"`.
- As cores estão em variáveis CSS no `:root` (verde institucional do IFSC).

## Aviso

Este guia é um material de apoio elaborado por servidores do câmpus e **não substitui** as normas e comunicações oficiais. Em caso de dúvida, consulte a Coordenadoria de Gestão de Pessoas (CGP) do câmpus.
