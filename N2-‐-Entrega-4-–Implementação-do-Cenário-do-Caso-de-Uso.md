# Projeto Minha Refeição — N2 (Entrega 4: Implementação do Cenário em Java)

**Disciplina:** Projeto de Software — Universidade Presbiteriana Mackenzie  
**Professora:** Profa. Ana Claudia Rossi  
**Cenário de Caso de Uso:** Assinar Plano de Refeições  

### Integrantes do Grupo
* **Giovani de Oliveira Cestari** — RA: 10738542
* **Guilherme Ruotolo da Costa** — RA: 10736376
* **Julio Cesar Nunes Mechi** — RA: 10737836

---

## 🔗 Links Oficiais da Entrega 4

* 🎥 **Vídeo de Explicação (UML ↔ Código Java e Execução do Sistema):** [**CLIQUE AQUI PARA ASSISTIR AO VÍDEO**](COLE_O_LINK_DO_SEU_VIDEO_AQUI)
* 💻 **Código-Fonte Completo em Java (Repositório Git):** [**Acessar Diretório `src/minharefeicao/` no GitHub**](https://github.com/GiovaniCestari/N2---Entrega-3-Diagrama-de-Sequencia-e-Diagrama-de-Classes-de-Projeto/tree/main/src/minharefeicao)
* 📄 **Instruções de Compilação e Execução (`README.md`):** [**Acessar ReadMe do Projeto**](https://github.com/GiovaniCestari/N2---Entrega-3-Diagrama-de-Sequencia-e-Diagrama-de-Classes-de-Projeto#readme)
* 💾 **Arquivos de Persistência Gerados (`.csv`):** [**Acessar Diretório `dados/` (`assinaturas.csv` e `itens_pedido.csv`)**](https://github.com/GiovaniCestari/N2---Entrega-3-Diagrama-de-Sequencia-e-Diagrama-de-Classes-de-Projeto/tree/main/dados)

---

## 1. Refinamentos da Modelagem (Aplicação do Feedback da Entrega 3)

Para garantir correspondência total entre o desenho da solução e a implementação em Java, aplicamos integralmente as melhorias indicadas no feedback da Entrega 3:
1. **Visão Unificada do Todo:** O Diagrama de Sequência do Fluxo Principal e o Diagrama de Classes de Projeto foram consolidados sem quebras em partes cronológicas, preservando a visão integral do cenário.
2. **Separação dos Fluxos Alternativos:** Para aumentar a legibilidade da distribuição de estímulos, o Fluxo Principal (Passos 1 a 55) foi separado em um diagrama próprio, enquanto os Fluxos Alternativos e de Exceção (**A1: Código SMS inválido e limite de 3 tentativas**; **A2: Pagamento recusado pela operadora de cartão**) foram representados em um diagrama dedicado.
3. **Nomes dos Estímulos Refletindo Ações de Negócio:** Substituímos verbos genéricos de preenchimento (`informar...`) por verbos de negócio na interação do Ator `Assinante` com a `TelaAssinatura`: `solicitarAutenticacaoSMS(celular)`, `confirmarAutenticacaoSMS(celular, codigoInformado)`, `selecionarPlanoEPreferencias(idPlano, listaPref)`, `incluirRefeicaoNoPedido(idRefeicao, qtde)`, `registrarLocalEntrega(dadosEndereco)` e `efetuarPagamentoAssinatura(numero, titular, validade)`.
4. **Encerramento das Interações na Fronteira:** Removemos os estímulos que retornavam da interface para o Ator, encerrando a resposta visual nos métodos de exibição da própria classe `TelaAssinatura <<Fronteira>>`.

---

## 2. Diagramas UML Sincronizados com a Implementação em Java

### 2.1. Diagrama de Sequência — Fluxo Principal Completo (Passos 1 a 55)
O diagrama abaixo detalha o fluxo principal completo do cenário **Assinar Plano de Refeições**, desde a autenticação por SMS até a autorização do pagamento e gravação nos arquivos `.csv` via `PersistenciaCSV`.

> *(Arraste aqui a imagem PNG do Diagrama de Sequência do Fluxo Principal)*

---

### 2.2. Diagrama de Sequência — Fluxos Alternativos e de Exceção (A1 e A2)
O diagrama abaixo modela separadamente os tratamentos de erro e exceção previstos no cenário:
* **Fluxo Alternativo A1:** Código SMS incorreto (quando `tentativas < 3`) e bloqueio da validação por excesso de tentativas (`tentativas >= 3`).
* **Fluxo Alternativo A2:** Transação não autorizada pela `OperadoraCartao`, acionando `registrarRecusa()` na entidade `Pagamento` e exibindo o erro na `TelaAssinatura`.

> *(Arraste aqui a imagem PNG do Diagrama de Sequência dos Fluxos Alternativos)*

---

### 2.3. Diagrama de Classes de Projeto Completo
O Diagrama de Classes de Projeto reflete todas as classes, atributos, visibilidades, relacionamentos (herança/polimorfismo em `Refeicao`, composição em `Pedido` e `ItemPedido`, agregação em `Cardapio`) e assinaturas de métodos implementados no código Java.

> *(Arraste aqui a imagem PNG do Diagrama de Classes de Projeto)*

---

## 3. Correspondência Direta: Modelos UML ↔ Código-Fonte Java

O projeto Java foi estruturado no pacote `minharefeicao` respeitando rigorosamente o encapsulamento e a divisão arquitetural em camadas (**Fronteira**, **Controller**, **Entidade**, **Coleções** e **Persistência**):

| Estereótipo UML | Objeto / Classe no Diagrama UML | Arquivo `.java` no Repositório | Métodos Implementados (Assinaturas Idênticas aos Diagramas) |
| :--- | :--- | :--- | :--- |
| `<<Fronteira>>` | `viewAssinatura : TelaAssinatura` | `src/minharefeicao/fronteira/TelaAssinatura.java` | `solicitarAutenticacaoSMS()`, `confirmarAutenticacaoSMS()`, `selecionarPlanoEPreferencias()`, `incluirRefeicaoNoPedido()`, `registrarLocalEntrega()`, `efetuarPagamentoAssinatura()`, `confirmarEnvioSMS()`, `exibirErroSMS()`, `exibirPlanosDisponiveis()`, `exibirCardapio()`, `atualizarBarraProgresso()`, `exibirResumoParaPagamento()`, `exibirConfirmacaoSucesso()`, `exibirErroPagamento()` |
| `<<Fronteira>>` | `opCartao : OperadoraCartao` | `src/minharefeicao/fronteira/OperadoraCartao.java` | `autorizarTransacao(Pagamento pg)` |
| `<<Controller>>` | `ctrlAssinatura : CtrlAssinatura` | `src/minharefeicao/controller/CtrlAssinatura.java` | `solicitarCodigoSMS()`, `validarCodigoSMS()`, `iniciarAssinatura()`, `addRefeicao()`, `definirEnderecoEntrega()`, `processarPagamento()` |
| `<<Collection>>` | `: Refeicao (CatalogoRefeicoes)` | `src/minharefeicao/colecao/CatalogoRefeicoes.java` | `filtrarPorPreferencias(List<PreferenciaAlimentar> listaPref)`, `buscarRefeicao(String idRefeicao)` |
| `<<Collection>>` | `: ItemPedido (ColecaoItensPedido)` | `src/minharefeicao/colecao/ColecaoItensPedido.java` | `add(ItemPedido ip)`, `calcularTotalPorcoes()` |
| `<<Entidade>>` | `a : Assinante` | `src/minharefeicao/entidade/Assinante.java` | `buscarPorCelular(String celular)`, `autenticar()`, `vincularPreferencias(List<PreferenciaAlimentar> listaPref)` |
| `<<Entidade>>` | `c : CodigoConfirmacao` | `src/minharefeicao/entidade/CodigoConfirmacao.java` | `criarCodigo(String celular)`, `validar(String codigoInformado)`, `atingiuLimiteTentativas()` |
| `<<Entidade>>` | `PreferenciaAlimentar` | `src/minharefeicao/entidade/PreferenciaAlimentar.java` | Construtor e getters encapsulados (`id`, `nome`, `descricao`) |
| `<<Entidade>>` | `pl : Plano` | `src/minharefeicao/entidade/Plano.java` | `buscarPlano(String idPlano)`, `listarTodos()` |
| `<<Entidade>>` | `ca : Cardapio` | `src/minharefeicao/entidade/Cardapio.java` | `buscarCompativeis(List<PreferenciaAlimentar> listaPref)` |
| `<<Entidade>>` | `r : Refeicao` *(Abstrata)* | `src/minharefeicao/entidade/Refeicao.java` | `verificarCompatibilidade(List<PreferenciaAlimentar> listaPref)`, `abstract obterDescricaoCategoria()` |
| `<<Entidade>>` | `PratoPrincipal`, `Acompanhamento`, `Sobremesa` | `src/minharefeicao/entidade/PratoPrincipal.java`, `Acompanhamento.java`, `Sobremesa.java` | Sobrescrita polimórfica `@Override obterDescricaoCategoria()` |
| `<<Entidade>>` | `as : Assinatura` | `src/minharefeicao/entidade/Assinatura.java` | `criar(Assinante a, Plano pl)`, `vincularEndereco(Endereco en)`, `calcularValorTotal()`, `atualizarStatus()`, `ativarAssinatura()`, `gerarProtocoloEPrevisaoEntrega()` |
| `<<Entidade>>` | `pe : Pedido` | `src/minharefeicao/entidade/Pedido.java` | `criarPedidoInicial()`, `adicionarItem(Refeicao r, int qtde, int limitePlano)`, `validarLimiteRefeicoes(int limitePlano)`, `aprovarPedido()` |
| `<<Entidade>>` | `ip : ItemPedido` | `src/minharefeicao/entidade/ItemPedido.java` | `criar(Refeicao r, int qtde)`, `calcularSubtotalPorcoes()` |
| `<<Entidade>>` | `en : Endereco` | `src/minharefeicao/entidade/Endereco.java` | `criar(Map<String, String> dadosEndereco)`, `validarCEP()` |
| `<<Entidade>>` | `cc : CartaoCredito` | `src/minharefeicao/entidade/CartaoCredito.java` | `criar(String numero, String titular, String validade)`, `validarDadosCartao()` |
| `<<Entidade>>` | `pg : Pagamento` | `src/minharefeicao/entidade/Pagamento.java` | `criar(double valorTotal, CartaoCredito cc)`, `confirmarAutorizacao()`, `registrarRecusa()` |
| `<<Persistence>>` | `csv : PersistenciaCSV` | `src/minharefeicao/persistencia/PersistenciaCSV.java` | `salvarAssinatura(Assinatura as)`, `exibirConteudoCSV()` |

---

## 4. Persistência de Dados em Arquivo CSV

Conforme solicitado nos requisitos da Entrega 4, implementamos a persistência em disco utilizando arquivos no formato **`.csv`** dentro do diretório `dados/`:

1. **`dados/assinaturas.csv`:** Registra o protocolo gerado, celular do assinante, plano contratado, valor total, status da assinatura (`ATIVA`), status do pedido (`APROVADO`), status do pagamento (`AUTORIZADO`), previsão da primeira entrega e endereço completo.
2. **`dados/itens_pedido.csv`:** Registra todos os itens de refeição selecionados durante o `loop` de montagem do cardápio vinculados ao protocolo da assinatura e ao ID do pedido, incluindo a descrição polimórfica da categoria (`Prato Principal`, `Acompanhamento`, `Sobremesa`) e a quantidade de porções.

**Exemplo de registro gravado em `dados/assinaturas.csv`:**
```csv
PROTOCOLO;CELULAR_ASSINANTE;ID_PLANO;NOME_PLANO;VALOR_TOTAL;STATUS_ASSINATURA;STATUS_PEDIDO;STATUS_PAGAMENTO;PREVISAO_ENTREGA;ENDERECO
MR-2026-4821;(11) 99876-5432;PLANO_SEM_5;Plano Semanal Compacto (5 refeicoes);149.90;ATIVA;APROVADO;AUTORIZADO;13/11/2026;Rua da Consolacao, 930 (Bloco B) - Consolacao, Sao Paulo/SP - CEP: 01302-907