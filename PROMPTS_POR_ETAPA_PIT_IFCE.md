# Prompts por etapa (para reduzir erros e manter foco no Codex)

Use cada etapa em sequência. Só avance quando a etapa anterior estiver funcional.

## Etapa 1 — Scaffold e arquitetura
```text
Crie o esqueleto de um app desktop Python com PySide6 para controle mensal do PIT do IFCE.

Entregue:
- Estrutura de pastas modular
- main.py inicializável
- Tela principal com navegação por abas (Dashboard, Tarefas, Importação, Relatórios, Configurações)
- Configuração de logging
- requirements.txt
- README inicial com instruções de execução

Use nomes em português nos labels da interface.
```

## Etapa 2 — Banco SQLite + modelos
```text
Implemente camada de banco com SQLite + SQLAlchemy e migração inicial.

Crie modelos/tabelas:
- configuracoes_usuario
- pit_mensal
- tarefas
- registros_execucao
- historico_importacao
- logs
- backups

Inclua:
- relacionamentos corretos
- índices essenciais
- script para criar banco
- dados de exemplo para desenvolvimento
```

## Etapa 3 — CRUD de PIT e tarefas
```text
Implemente CRUD completo de PIT mensal e tarefas com validações:
- impedir duplicidade de mês/ano sem confirmação
- validar campos numéricos e datas
- exclusão com confirmação
- filtros por mês, ano, status e texto

Atualize a UI para exibir tabela ordenável e pesquisável.
```

## Etapa 4 — Importação de PDF com revisão
```text
Implemente importação de PIT em PDF com pdfplumber (ou PyMuPDF):
- selecionar PDF
- extrair tarefas (heurística robusta)
- abrir tela de conferência
- permitir edição antes de salvar
- caso extração parcial, permitir complemento manual
- salvar histórico de importação

Não bloquear a UI durante leitura (usar QThread/worker).
```

## Etapa 5 — Registro do realizado
```text
Implemente tela de detalhe da tarefa com:
- dados originais do PIT
- histórico de execuções
- formulário para nova execução
- atualização de status e percentual
- comparativo previsto x realizado
- timeline de alterações

Permita múltiplos registros por tarefa.
```

## Etapa 6 — Dashboard e indicadores
```text
Implemente Dashboard mensal com:
- totais de tarefas previstas/concluídas/em andamento/não realizadas
- carga horária prevista x executada
- percentual geral de execução
- busca por palavra-chave

Atualize os cards em tempo real ao alterar dados.
```

## Etapa 7 — Relatórios e exportações
```text
Implemente módulo de relatórios:
- mensal consolidado (PDF)
- por tarefa
- comparativo entre meses
- sintético
- analítico

Implemente exportação:
- CSV/Excel
- backup do banco

Garantir layout limpo e profissional nos PDFs.
```

## Etapa 8 — Build Windows (.exe)
```text
Prepare empacotamento com PyInstaller:
- arquivo .spec ou script build_exe.bat
- ícone opcional
- instruções no README para gerar executável no Windows
- tratar paths de recursos para modo empacotado

Entregar checklist de distribuição local.
```

## Etapa 9 — Hardening e melhorias futuras
```text
Faça revisão final de qualidade:
- tratamento de exceções e mensagens amigáveis
- melhoria de usabilidade
- validação completa
- testes básicos automatizados

No README inclua seção:
- melhorias futuras (gráficos, alertas, metas, histórico anual)
- limitações conhecidas
```
