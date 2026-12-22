# Treinador de Concurso com IA

Prompt que transforma a IA em um treinador de estudos para concursos públicos. O método é resolver questões no estilo da banca, com placar, caderno de erros, missão diária e painel de desempenho. Serve para qualquer concurso.

## O que o treinador faz

| Recurso | Descrição |
|---|---|
| **Entrevista inicial** | Pergunta só o que falta sobre o concurso e a rotina |
| **Questões no estilo da banca** | Uma por vez, certo/errado ou múltipla escolha |
| **Placar e nota líquida** | Considera a penalização por erro, se houver |
| **Caderno de erros** | Atualizado a cada erro |
| **Missão do dia** | Meta curta, ajustada ao seu desempenho |
| **Mini-aula dos erros** | Regra, exemplos, pegadinha da banca e como resolver |
| **Arquivos de estudo** | Resumos em DOCX por matéria, histórico e dashboard |

## Arquivos

```
prompt.md               # Prompt completo, com campos [ ] para preencher
modelo_dashboard.html   # Modelo visual do painel de desempenho (em branco)
README.md               # Este arquivo
```

## Como usar

1. **Crie uma pasta** para o seu concurso no computador.
2. **Copie o `prompt.md`** para ela.
3. **Crie dentro dela a subpasta `00_Dashboard`** e coloque ali o `modelo_dashboard.html`. O prompt procura o modelo nesse lugar.
4. **Preencha os campos `[ ]`** das seções MEU CONTEXTO e CRONOGRAMA SEMANAL. O que não souber pode ficar em branco.
5. **Conecte a pasta** no aplicativo do Claude para desktop, para que ele salve os arquivos.
6. **Comece** com: `Siga o prompt.md da pasta. Vamos estudar.`

Também funciona sem pasta: cole o prompt em uma conversa e, no fim, guarde o Relatório da Sessão. Cole esse relatório na conversa seguinte para continuar de onde parou.

## Como responder

- **Certo/errado:** `C`, `E` ou `X` (em branco)
- **Múltipla escolha:** `A` a `E`, ou `X` para deixar em branco
- **Várias de uma vez:** `1-C, 2-E, 3-C`

## Comandos

| Comando | Função |
|---|---|
| `/missao` | Mostra ou recalcula a missão do dia |
| `/questoes [n]` | Define a quantidade da próxima sessão |
| `/mais` e `/menos` | Aumenta ou diminui 5 questões |
| `/simulado` | Prova completa no formato do edital |
| `/duvida [pergunta]` | Explicação objetiva, com fixação |
| `/placar` | Desempenho por matéria e evolução |
| `/aula` | Mini-aula dos erros do bloco |
| `/fechar` | Encerra o bloco, sem salvar arquivos |
| `/dashboard` | Mostra o painel |
| `/arquivos` | Salva ou atualiza os arquivos |
| `/encerrar` | Finaliza a sessão e salva tudo |

## Regras principais

- Assunto ou matéria com menos de **70%** de acerto é ponto fraco e ganha prioridade.
- **Nota líquida** = acertos − erros, quando um erro anula um acerto.
- Duas sessões seguidas com 80% ou mais: +5 questões ou questões mais difíceis.
- Abaixo de 50%: menos questões e mais explicação.

## Limitações

- As questões são **elaboradas pela IA** no estilo da banca, não são provas reais. Confira o gabarito em caso de dúvida.
- Leis mudam: valide o texto legal na fonte oficial.
- Confirme datas e regras sempre no **edital oficial**.
- Salvar DOCX e dashboard exige uma IA com acesso a arquivos.
