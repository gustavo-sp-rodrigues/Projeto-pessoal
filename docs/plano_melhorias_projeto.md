# Plano de melhorias — Vôlei SP

## Objetivo e situação

Consolidar a aplicação para a entrega do primeiro semestre, respeitando HTML, CSS, JavaScript, Node.js, MySQL e a arquitetura do web-data-viz.

Este documento é uma proposta: as mudanças na aplicação ainda precisam de aprovação. Alterações no banco, dependências ou scripts do package.json exigem autorização específica. Não é necessário adicionar novas funcionalidades para executar as primeiras etapas.

Referência acadêmica: `docs/Pesquisa e Inovação - Projeto Individual 2026-2.pdf`, especialmente páginas 4 a 8. A avaliação considera funcionamento, aplicação das disciplinas, documentação, evolução e entendimento do código.

## 1. Avaliação do Trello

Fonte: `docs/trello.JPG`. A imagem mostra as listas backlog, to do, Doing, review e do. É possível avaliar os títulos e a distribuição dos cartões, mas não confirmar descrições, prazos ou checklists que estejam dentro deles.

### Pontos positivos

- Há um fluxo que separa tarefas planejadas, em execução, em revisão e aparentemente concluídas.
- Apenas um cartão está em Doing, o que ajuda a manter o foco.
- Os cartões representam diferentes disciplinas: banco, VM, cálculos, frontend e apresentação.
- A lista review permite conferir a entrega antes de considerá-la pronta.

### Ajustes recomendados

- Padronizar as listas para: **Backlog → A fazer → Em andamento → Em revisão → Concluído**. Confirmar antes se a lista do realmente significa concluído.
- Usar títulos com ação e resultado. Exemplo: substituir “pág dashboard” por “Implementar dashboard com médias e comentários por local”.
- Dividir cartões amplos, como “Banco de dados”, em tarefas verificáveis: modelo lógico, tabelas, relacionamentos, views e teste da integração.
- Colocar “escrever script da apresentação” em revisão somente quando o roteiro estiver escrito e pronto para conferência.
- No cartão de views, conferir nomes, colunas e execução no MySQL antes de marcar como concluído. Criar views não é, por si só, garantia de funcionamento.
- Acrescentar etiquetas simples: Frontend, Backend, Banco, Documentação e Apresentação.
- Registrar prioridade, prazo, checklist e evidência nos cartões. Isso é uma recomendação; a imagem não permite afirmar se já existem.
- Manter no máximo uma ou duas tarefas em andamento.

### Modelo de cartão

**Título:** Validar as três notas antes de salvar uma avaliação.

**Objetivo:** impedir notas fora de 1 a 5 e manter os cálculos consistentes.

**Arquivos:** `public/js/dashboard.js` e `src/controllers/comentarioController.js`.

**Checklist:** validar frontend; validar backend; testar nota 0; testar nota 6; testar avaliação válida.

**Condição de conclusão:** entradas inválidas não geram INSERT e uma avaliação válida continua funcionando.

**Evidência:** resultado do teste, commit e explicação da regra aplicada.

## 2. Prioridade alta — regras de entrada e cálculos

### Arquivos envolvidos

- `public/js/dashboard.js`: funções enviar_comentario(), preencher_kpis() e media_categoria().
- `src/controllers/comentarioController.js`: validação antes de chamar o model.
- `public/cadastro.html` e `src/controllers/usuarioController.js`: validações do cadastro.

### Mudanças propostas

1. Converter e validar as três notas: precisam ser números inteiros de 1 a 5.
2. Validar comentário sem apenas espaços e com no máximo 230 caracteres também no backend.
3. Validar identificadores como inteiros positivos; isso não substitui autenticação no servidor.
4. Validar nome, e-mail e senha no backend, incluindo limites compatíveis com as colunas. Repetir as regras do frontend para que requisições diretas não as ignorem.
5. Definir uma única regra para médias: contabilizar apenas notas inteiras entre 1 e 5, tanto no KPI geral quanto por categoria. A quantidade de avaliações continua sendo a quantidade de registros.
6. Inspecionar registros antigos por consulta de leitura antes de decidir se precisam de correção. Não apagar ou alterar dados automaticamente.

### Verificação

- Notas 0, 6, negativas, fracionárias ou não numéricas são rejeitadas.
- Comentário vazio, apenas com espaços ou longo demais é rejeitado.
- Lista vazia não causa divisão por zero.
- Com notas 5/4/3 e 3/2/5, a média geral é 3,7; as categorias são 4,0, 3,0 e 4,0.
- O comportamento para registros antigos inválidos é o mesmo nos dois cálculos.

## 3. Prioridade alta — consulta, mensagens e demonstração

### Arquivos envolvidos

- `public/js/dashboard.js` e `public/index.html`.
- `public/dashboard_pelezao.html`, `public/dashboard_villa.html` e `public/dashboard_sesc.html`.
- `public/css/style_dashsboard.css`, caso seja necessário estilizar mensagens.

### Mudanças propostas

1. Verificar resposta.ok antes de tratar respostas de consulta como listas de avaliações.
2. Mostrar carregamento, ausência de avaliações e falha de consulta com mensagens diferentes.
3. Preencher comentários e KPIs independentemente do gráfico. Se Chart.js não estiver disponível, mostrar um aviso para o gráfico sem impedir os comentários.
4. Apresentar falhas de envio na interface e impedir cliques repetidos enquanto o envio está em andamento.
5. No index, diferenciar falha de consulta de contagem realmente igual a zero.

### Verificação ponta a ponta

Cadastrar → fazer login → avaliar cada local → confirmar comentário, KPI e gráfico → recarregar → trocar local → conferir totais no index → encerrar sessão.

Testar também consulta com banco indisponível e gráfico com biblioteca indisponível. Visitantes devem continuar vendo os dados públicos.

## 4. Prioridade alta — banco reproduzível

### Arquivos envolvidos

- `assets/banco_site.sql` e `assets/selects.sql`.
- Novo `assets/atualizacao_banco_volei.sql`, somente se aprovada uma atualização do banco existente.
- `README.md` e `docs/passo_a_passo_conectar_bd.md`.

### Mudanças propostas

1. Definir banco_site.sql como referência de criação do banco do vôlei e documentar a execução posterior de selects.sql para criar as views.
2. Confirmar que todas as views usadas pelos models existem no banco configurado e expõem as colunas esperadas.
3. Preservar os scripts antigos e explicar que são versões anteriores ou material legado, evitando execução acidental.
4. Propor notas numéricas, campos obrigatórios com NOT NULL e e-mail com UNIQUE.
5. Antes de adicionar restrições ou converter tipos no banco existente, consultar duplicidades, campos nulos e notas inválidas. Preparar atualização compatível com os dados e pedir autorização para executá-la.

### Condição de conclusão

Em um banco de teste autorizado, seguir a documentação permite criar tabelas, locais e views e executar cadastro, login e consultas. Nenhuma atualização deve recriar ou apagar automaticamente o banco utilizado pelo desenvolvedor.

## 5. Prioridade média — HTML, CSS e legibilidade

### Arquivos envolvidos

- `public/index.html`, `public/login.html`, `public/cadastro.html` e as três dashboards.
- `public/css/style_home_volei.css`, `public/css/style_login_volei.css` e `public/css/style_dashsboard.css`.

### Mudanças propostas

1. Corrigir fechamento e aninhamento de tags no index e posicionar os scripts dentro da estrutura HTML.
2. Usar lang="pt-BR", corrigir a associação do label de e-mail e identificar botões de mostrar senha com um nome acessível.
3. Incluir descrições nas imagens informativas; manter alt vazio nas imagens puramente decorativas.
4. Remover apenas a declaração duplicada de alternar_senha() no cadastro, preservando seu comportamento.
5. Manter let e snake_case nas variáveis e funções próprias dos trechos alterados.
6. Ajustar larguras rígidas e adicionar media queries simples para empilhar cartões e colunas em telas menores, preservando cores e identidade visual.
7. Reaproveitar estilos já existentes; não remover módulos legados nem unificar dashboards nesta etapa.

### Verificação

Conferir desktop e larguras de aproximadamente 768 e 375 pixels, navegação por teclado, associação dos labels e ausência de sobreposição ou rolagem horizontal causada pelo layout.

## 6. Prioridade média — documentação e entrega acadêmica

### Arquivos envolvidos

- `README.md`, `docs/espicificacacao.md`, `docs/plano.md`, `docs/passo_a_passo_conectar_bd.md` e `docs/alteracoes_realizadas.md`.
- Novo `docs/diario_prompts.md` como índice dos registros existentes e das novas interações.
- `docs/roteiro_explicacao_medias.md`, criado para apoiar a apresentação das funções.

### Mudanças propostas

1. Completar README com tema, público, tecnologias, requisitos, configuração, inicialização, scripts SQL e links para documentação.
2. Atualizar a especificação para o vôlei, retirando referências indevidas a espécies e água. Corrigir os endpoints e caminhos descritos como atuais.
3. Identificar documentos históricos como históricos, preservando o registro da evolução.
4. Organizar o Diário de Prompts com data, pedido, assistente utilizado, código aproveitado, alterações feitas e aprendizado. Não inventar registros antigos: vincular as conversas existentes e marcar informações desconhecidas.
5. Documentar a VM Linux e como demonstrar que somente o banco está nela, sem publicar credenciais.
6. Registrar link do Trello, modelo lógico e evidências de testes.
7. Preparar roteiro de 10 minutos com história pessoal, valores, problema, solução, demonstração, dificuldades, superação e gratidão.

## 7. Evolução de segurança — aprovação específica

### Consultas parametrizadas

**Arquivos:** `src/database/config.js`, `src/models/usuarioModel.js` e `src/models/comentarioModel.js`.

Adaptar executar() para receber SQL e parâmetros, usando os recursos de mysql2 já instalado. Substituir valores interpolados por placeholders nos models do fluxo do vôlei. Remover logs de senhas e comandos SQL contendo credenciais. Conferir erros de conexão e consulta, garantindo rejeição correta da Promise.

**Verificação:** nomes e comentários com apóstrofos funcionam como texto; a entrada não altera a estrutura da consulta. Outros models legados devem continuar compatíveis com a assinatura de executar().

### Hash e sessão autenticada no servidor

**Arquivos previstos:** `src/controllers/usuarioController.js`, `src/models/usuarioModel.js`, `src/controllers/comentarioController.js`, `app.js`, `public/login.html`, `public/js/dashboard.js`, `public/js/sessao.js` e scripts de atualização do banco.

Definir com o professor uma solução permitida para hash e sessão. Salvar hash em vez de senha legível e obter a identidade do autor pela sessão validada no backend, sem confiar no fk_usuario enviado pelo navegador. Integrar login, envio de comentário e logout ao mesmo mecanismo.

Qualquer biblioteca adicional e alteração em package.json dependem de aprovação. A capacidade da coluna de senha e a transição de contas existentes precisam de um plano autorizado antes da implementação.

**Verificação:** visitante não publica diretamente pela API; usuário autenticado não publica em nome de outra conta; logout invalida a sessão; senhas não aparecem em logs ou respostas.

## 8. Ordem sugerida e conclusão

1. Aprovar escopo e atualizar os cartões do Trello.
2. Corrigir validações e consistência das médias.
3. Melhorar tratamento de consultas e mensagens.
4. Consolidar scripts e validar a integração com o banco.
5. Revisar HTML, CSS e documentação.
6. Implementar segurança adicional conforme autorização e material permitido.
7. Ensaiar apresentação e explicação do fluxo frontend → backend → banco.

Cada etapa só vai para Concluído depois de verificação. Registrar resultados, dificuldades e aprendizado no cartão e na documentação. Commits são feitos somente com autorização do desenvolvedor.
