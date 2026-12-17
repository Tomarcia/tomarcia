# Histórico do projeto — Nightmare Kart

**Período documentado:** 10/12/2026 a 16/12/2026  
**Atualizado:** 16/12/2026

Este registro resume as principais decisões, arquivos conferidos e alterações realizadas desde o início do chat. As datas dos pacotes locais são datas dos arquivos no computador, não números oficiais de versão do jogo.

## 10/12/2026 — início do projeto

- Foram compartilhadas capturas das telas de opções e compatibilidade do Nightmare Kart como referência. Nenhuma configuração do jogo foi alterada durante esta etapa.
- O pedido inicial foi criar um repositório público no GitHub chamado Tomarcia/tomarcia para reunir o jogo base jogável no Nintendo Switch e manter as versões organizadas.
- A visibilidade pública foi escolhida e o repositório foi criado.

## 10–11/12/2026 — identificação dos arquivos e build local

- A pasta de origem foi esclarecida como CARAFE, e o projeto foi identificado como Nightmare Kart.
- O usuário esclareceu que a build de Switch atualizada no CARAFE foi preparada a partir da versão de PC obtida no itch.io. O registro anterior do trabalho informa que o pacote atualizado foi 056528b49d286000.nsp e manteve o mesmo Title ID da build anterior.
- Na conferência da pasta CARAFE foram encontrados dois pacotes NSP, com datas de arquivo de 29/10/2026 e 11/12/2026. A pasta .carafe/build estava vazia; não foram encontrados fontes ou patches separados.
- Na última anotação do trabalho, o Switch aparecia desconectado do CARAFE. A cópia e instalação da build atualizada e a verificação da mensagem “SERIAL COM” ficaram pendentes.

## 16/12/2026 — pesquisa e organização no GitHub

- Foi consultada a página de início do REA. Ela descreve a conexão de ferramentas de investigação a um agente de programação; o REA não foi instalado nem usado para extrair ou reconstruir o código do jogo.
- Foram consultadas as páginas oficiais do Nightmare Kart no itch.io e na Steam. Os links foram incluídos na documentação; na consulta feita, não foi localizado um repositório oficial de código-fonte.
- Os pacotes NSP, arquivos do jogo e código extraído não foram enviados ao GitHub. Não foram encontrados patches ou fontes próprios separados para publicar.
- Foi criado Nightmare-Kart/README.md com uma descrição do projeto e links oficiais. A seção “Versões e arquivos” foi removida desse README a pedido do usuário; o histórico separado continua em versions.md.
- Nightmare-Kart/versions.md registra os dois pacotes locais pelas datas dos arquivos e anota que a build atualizada ainda precisa ser instalada e testada.
- A descrição pública do repositório foi definida como: “Port comunitário de Nightmare Kart para Nintendo Switch: documentação, histórico de builds locais e resultados de testes.”
- Durante a organização, um registro foi criado temporariamente num caminho aninhado incorreto, removido e substituído pelo arquivo versions.md no local correto.

## Estado atual

O repositório público contém documentação e links para as páginas oficiais. Não contém os pacotes NSP, recursos do jogo, código-fonte extraído ou patches. Os arquivos locais de CARAFE permanecem no computador.

## Pendências registradas

1. Instalar e testar no Switch o pacote atualizado localmente.
2. Verificar se a mensagem “SERIAL COM” desapareceu após o teste.
3. Se houver fontes, patches ou ferramentas próprias que possam ser compartilhados, adicioná-los ao repositório com notas de versão e resultados de teste.
