# Prompt completo para o Codex — App Desktop PIT IFCE

Copie e cole o prompt abaixo no Codex para gerar a **primeira versão funcional completa** do aplicativo.

```text
Você é um engenheiro de software sênior. Crie um aplicativo desktop executável para Windows, com interface moderna, simples e funcional, para controle do meu Planejamento Individual de Trabalho (PIT) do IFCE.

# 1) Objetivo do app
O sistema deve me permitir importar mensalmente um arquivo PDF do meu PIT, identificar as tarefas previstas no mês e me permitir registrar, acompanhar e editar o que foi efetivamente realizado em cada tarefa.

# 2) Restrições e requisitos gerais
- Aplicativo desktop local (não web), com geração de executável para Windows.
- Interface em português do Brasil.
- Funcionar 100% offline após instalado.
- Armazenamento local em SQLite.
- Opção de backup e restauração.
- Foco em estabilidade, simplicidade e segurança dos dados.
- Código limpo, modular, comentado e com tratamento de exceções.

# 3) Stack preferencial
- Python 3.12+
- PySide6 (preferencial) ou PyQt6
- SQLite + SQLAlchemy
- Extração de PDF: pdfplumber ou PyMuPDF
- Relatórios PDF: reportlab
- Empacotamento: PyInstaller

Se optar por outra stack, justificar no README.

# 4) Funcionalidades obrigatórias
## 4.1 Configurações do usuário
Tela com:
- Nome do servidor
- Cargo/função
- Setor
- Campus
- SIAPE (opcional)
- Ano de referência
- Pasta padrão para relatórios e backups

## 4.2 Importação mensal de PIT em PDF
Tela “Importar PIT” com fluxo:
1. Selecionar PDF
2. Ler conteúdo
3. Extrair tarefas previstas
4. Exibir prévia para conferência
5. Permitir editar dados extraídos antes de salvar

Extrair quando possível:
- mês/ano de referência
- descrição/título da tarefa
- categoria
- carga horária prevista
- quantidade/meta prevista
- observações

Regras:
- PDF irregular → permitir complemento manual
- nunca apagar sem confirmação
- registrar histórico de importações por mês
- se já existir PIT do mês, perguntar: substituir / mesclar / cancelar

## 4.3 Estrutura de tarefas
Cada tarefa deve conter no mínimo:
- id
- mês/ano
- título
- descrição detalhada
- categoria
- carga horária prevista
- quantidade/meta prevista
- status
- observações do PIT

## 4.4 Registro do realizado
Para cada tarefa:
- descrição do que foi realizado
- data
- quantidade executada
- carga horária executada
- percentual de conclusão
- situação (não iniciada, em andamento, concluída, parcialmente concluída, não realizada)
- justificativa (quando necessário)
- observações adicionais

Permitir múltiplos registros por tarefa no mesmo mês.

## 4.5 Dashboard
Tela principal com:
- filtro por mês/ano
- total de tarefas previstas
- total concluídas
- total em andamento
- total não realizadas
- total de CH prevista
- total de CH executada
- percentual geral de execução
- tabela de tarefas
- busca por palavra-chave

## 4.6 Tabela de tarefas
Colunas:
- mês
- tarefa
- categoria
- CH prevista
- CH executada
- quantidade prevista
- quantidade realizada
- status
- percentual de execução

Ações:
- ordenar
- filtrar
- editar
- excluir (com confirmação)
- abrir detalhes
- marcar como concluída rapidamente

## 4.7 Detalhe da tarefa
Modal/tela com:
- dados originais do PIT
- histórico de registros
- formulário para nova atualização
- edição de status
- observações
- linha do tempo de alterações
- campo comparativo: "previsto no PIT" x "realizado"

## 4.8 Relatórios
Implementar:
- relatório mensal consolidado (PDF)
- relatório por tarefa
- comparativo entre meses
- sintético
- analítico

Relatório mensal PDF deve conter:
- identificação do servidor
- mês/ano
- tarefas previstas
- realizado por tarefa
- CH prevista x executada
- status
- observações/justificativas
- totalizadores finais
- layout profissional e limpo

## 4.9 Exportações
- PDF (relatório mensal)
- CSV/Excel dos dados do mês
- backup completo do banco

## 4.10 Cadastro manual
- criar PIT manualmente
- adicionar tarefa manualmente
- duplicar tarefas de mês anterior
- copiar estrutura de mês anterior para mês atual

# 5) Validações e confiabilidade
- não permitir mês duplicado sem aviso
- validar datas e campos numéricos
- logs de erro amigáveis
- não bloquear a interface durante leitura de PDF (usar thread/worker)

# 6) Banco de dados (SQLite)
Criar tabelas para:
- configuracoes_usuario
- pit_mensal
- tarefas
- registros_execucao
- historico_importacao
- logs
- backups

# 7) Estrutura do projeto
Organizar em:
- app/ui
- app/services
- app/database
- app/models
- app/reports
- app/utils
- tests
- README.md
- requirements.txt
- build_exe.bat (ou .ps1)

# 8) Entrega esperada
Gerar:
- código-fonte completo
- requirements.txt
- README com instruções de instalação/uso/build
- script de build com PyInstaller
- dados de exemplo para teste
- aplicação pronta para empacotamento em .exe

# 9) Critérios de qualidade
- arquitetura clara e modular
- orientação a objetos quando fizer sentido
- funções documentadas
- tratamento de exceções
- mensagens amigáveis na UI
- boa experiência de uso para rotina administrativa

# 10) Fluxo de usuário esperado
1. Abrir app
2. Selecionar mês
3. Importar PDF do PIT
4. Revisar e ajustar extração
5. Salvar PIT do mês
6. Registrar atualizações de execução ao longo do mês
7. Gerar relatório mensal consolidado em PDF

Implemente agora a primeira versão funcional completa.
No final, inclua seção "Melhorias Futuras" com sugestões de gráficos, alertas de pendência, metas e histórico anual.
```
