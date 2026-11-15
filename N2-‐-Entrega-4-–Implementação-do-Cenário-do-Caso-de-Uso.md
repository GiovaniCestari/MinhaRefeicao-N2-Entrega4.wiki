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
2. **Separação dos Fluxos Alternativos:** Para aumentar a legibilidade da distribuição de estímulos, o Fluxo Principal (Passos 1 a 62) foi separado em um diagrama próprio, enquanto os Fluxos Alternativos e de Exceção (**FA1: Código SMS inválido e limite de 3 tentativas**; **FA2: Quantidade de refeições acima do limite do plano**; **FA3: Pagamento recusado pela operadora de cartão**) foram representados em um diagrama dedicado.
3. **Nomes dos Estímulos Refletindo Ações de Negócio:** Substituímos verbos genéricos de preenchimento (`informar...`) por verbos de negócio na interação do Ator `Assinante` com a `TelaAssinatura`: `solicitarAutenticacaoSMS(celular)`, `confirmarAutenticacaoSMS(celular, codigoInformado)`, `selecionarPlanoEPreferencias(idPlano, listaPref)`, `incluirRefeicaoNoPedido(idRefeicao, qtde)`, `registrarLocalEntrega(dadosEndereco)` e `efetuarPagamentoAssinatura(numero, titular, validade)`.
4. **Encerramento das Interações na Fronteira:** Removemos os estímulos que retornavam da interface para o Ator, encerrando a resposta visual nos métodos de exibição da própria classe `TelaAssinatura <<Fronteira>>`.

---

## 2. Diagramas UML Sincronizados com a Implementação em Java

### 2.1. Diagrama de Sequência — Fluxo Principal Completo (Passos 1 a 62)
O diagrama abaixo detalha o fluxo principal completo do cenário **Assinar Plano de Refeições**, desde a autenticação por SMS até a autorização do pagamento e gravação nos arquivos `.csv` via `PersistenciaCSV`.

![Diagrama de Sequência - Fluxo Principal Completo](https://www.plantuml.com/plantuml/png/dLZTRjis5BxNKn3PZLAaGTkj660aHbqdAJeqZL5tlTc6WPPeboijgeUKc_LjYbqCs6lanNP8YY8fArQsN8L7_BvpU7v9lr2QWcws8jjINgs1RXbH9PcpwkuRS4bcIl6A0ba8Madoc5o9vbQI1V2gu3KLP2wtjM1QaloQreoMajGKAFc9xkXnHXijgsQxOa2EpbRJ9vEZJ7tYbTcn9IjQVDg0RAfoBeK4yjsL_OjsAFsdG6iqyC9Q67rXdnjM5UoQAKKtR2RufY85gpI3QDS2JyQDcPLUqBBarOOyZpw_bBT3uYszRMcN_2iZJtzy4dqisPesGb_9IhklpmQiYlGUtZW3a5_2bgVPHruoifPIh-Hjbj52erzS1F1eX2eoGqbM1tvojEFiYzkY6w2_LXFodWaQ94S6zW4taREpAq1TZ0ETJbCIMSznIQM1tzGCC8v0dSZYEzaXaaA3I2sP9nBBP4H8CaSEa48mwBDOO7TcY-bMDwi_47jPQLxIaktfjofboJSIwTSSjhHexNVIm_1Q6BpDSukn_ns6K1MCxKuObYFwcDN7Ibws2ks_Uw32kAdGN5QA74t8Qyss4GXh1oNuoVZKR-ohuhLHrKEQvOX3NH0fbBJchRfsCMRbExPcF7XV-FL1Cy6eIv1-STXELXdWPLKoO8K3-iN80OlsW9ZdSq3NwEwKUanflR7Xenlic5MBwrOZQjNEXHuKLnYyWjFvyeFJh7OE6puQU7P-JfwUagKKIABftTztVqd2o0SgK85ROUEODRWVrRII7QTaURqav-UPQHlayTJrWGbHBGzq2FGnRiqB9Xf1uTYq7hwZs7CC8hCmXDlYZU2kh8Q1Pczc0GXCAdX2A9cSarMZ2WeB2NE77U28OLd9XkLEXx6kA_97Zr39sLa137TFfwG0xeqTijJZii3mE9osiC9NjW76HaGmRq7htgBjFd1PxRXrpt42D9w9rjR5_H1r7FU4wAIrwtMrbhYjb2Cnav-CptSsOVRZTeWj2MJmqAGbmuaVYFC3D8Uz79DfQDWXJ-_da_SHvFTbJuA8z5BSFAXqECVQwB1Rlk9W9uIwuAgM5TynhXuIPwpaPwV4pZ-gG-sw-nKZLrpWOBGImEO7T_-Oze1JHN3JMIWmDLJG35igTbJgRBfqMDjPLCvBApmX0XiADPz6SeLNMDwOUTqWEqnngD9tU4yq2POOD4Jo7qfz6aRpXDGYwYL6x6sDkFtscBUJTQ5Dv_PW2ydf2IhSixh5P2c3uGmZVP3FVNvjtIqmUVO9V9QgVPzuhLrfHgCP-mScbv0R6RnZRkecsqsU3eOnuBEOorPz6E0JiZOfQZltQ5GZO1QJ86SysasxQuspuTmnu6iUR5vnsnpOe8w8A7PIB4vKt-igMtfxJJuwGEoKQ3uSWiS-7UmXVaVUfp6rjkMQjSdyaBxo_Icvnhw2BnTyg4Yh_EuRSfk5IpNJEeIKDVb5IrItz6q3lvor-jnn9LDMyMyP8RrUWnKj6WxUBM-beyQwyw8JybcNx1YXgOs4z1eDlhuyvZ3S7fcGC8NYV8IGumDiAKyKJaBsqi9P1VZfdXG89eJAnkvBXHjSjEIk2vkxTGxk8Br0HjPq72WCVCOIVpSVxa8muA4MWIAFZMXCaWhRXvVDoaOUYzV4E3-E0RrZyJfrH50H6JiDBn0RpvpNVO_Rhti-zTA4ArRVNYdUf5cPzvoP-irVK4r0tZ7i5JWuKisnp_iLYIqLTNwby982O9kH6vosIkO9tN7l92up--N8gjAMv0-dv8AjSQ2sWrwIDn9ZOUOxlWw0RQYP-QpuwDuDPWCgQhPoOCZZRcn_s7ajHGlFpQL9-UVEo60lhIdWTuzHH8CTEU8drN1UtiSJ8REOfKVQXNn-kS34J7Q6Cx0gxdqnTNe5yLCqt47ytfnL3ntX-sI-aF3f9U6zAQNzkRsFwZ9hgV5VbSzU_JnxTp5xUt7p-sBsQdPz-VRzpV7OYE-F3fSe2ugfwj-TELKF6nNFJydbcXbfbvWToOb_cRgx9y6tAIRfB6pUJqsiJZmXT1JHrR5gjWoGKtFjNXhjJP-Dv6eDiZ0_mmNI1r6bEHiUyiCP-o16pv45jeIwoziBa_zEZaaHxOuk2qNlUk2flSN9JmZ3Hk-wrCDdMn7VSoDibX155jIRv1eSGtm1XL_xxDDA0cPkE-3Q5Rm7MYdp9CthJMH1Xym2HtoDJSZwBwu0xePiV8RqJMnv2kleuSEC7J8UDHIJRUUlumbZDoq6HyXz7GVfj2oaS3upiFWnzV-RpuQPUxSdDw-y7LUqw-EZ7MJgVr-o8pArodIEa9XsMvAgJdBF9JRytBfi2ZipEnVWYoarSxn1lS3fsMp5lm00)

---

### 2.2. Diagrama de Sequência — Fluxos Alternativos e de Exceção (FA1, FA2 e FA3)
O diagrama abaixo modela separadamente os tratamentos de erro e exceção previstos no cenário:
* **Fluxo Alternativo FA1:** Código SMS incorreto (quando `tentativas < 3`) e bloqueio da validação por excesso de tentativas (`tentativas >= 3`).
* **Fluxo Alternativo FA2:** Quantidade de refeições acima do limite do plano contratado: `Pedido.validarLimiteRefeicoes()` detecta o excesso, o item é removido via `ColecaoItensPedido.remover()`, a `LimiteRefeicoesExcedidoException` é tratada em `CtrlAssinatura.addRefeicao()` e a `TelaAssinatura` exibe o limite do plano (`exibirErroLimitePlano()`), solicitando o ajuste da seleção.
* **Fluxo Alternativo FA3:** Transação não autorizada pela `OperadoraCartao`, acionando `registrarRecusa()` na entidade `Pagamento` e exibindo o erro na `TelaAssinatura`.

![Diagrama de Sequência - Fluxos Alternativos](https://www.plantuml.com/plantuml/png/dLRDRkCs4BxhAGRkHG4STxEv6RQngc431lBNsjXBMnIqDFPoGv4AHRdf5dsNBdhegQUYJ-0Nwv2KJIfkaaLpSKZDVFDnvfiXtzM6QTEK8YaPbnlDIeIwW2dA_MVD5MHrpINJS2UOL70ESz4ygXeoOL1BPlYE5WW5mkmnn_sV-pyKfFFieW_px2rzc6UNPmbhZ99DkKODlT5wahqPzfBwdikAKJXOi_n-grKZYwaIIiDNS_SNMTJc5q6iZEQvOnfzmOS6POxNMDTiYvdWMmavIY8NMNsZ7kzOKN2vXOitqNw16zO8CrVIBFadX8lBv0EdesoKCclrc2GZ5tcIaBdXEQ-ODF1h0X2X_PQClcwj4fORukypHXI0KPvef-FUst7ysPkOHhCVv11MA5ZOwLctzsG4ez5S4pNacasw77ggcjAIAUj-Mw5cXTBCRpd_uzvB8BdHeijasjbnI7QBGAQ4ePKGg4zGdACg-5QHqORhakKj2xzxk_v803DfUC4AVEfUeVM_mu8Ntid_U-AKs-2vuKhMq1l2mc0PEP5oQ8S-MQO7mvDGMnUARKdZqhJH3gkJWCbuxCKUQvtqV46dtVzj3mRBwoKiv6x_MH0FK0rSyP8RrmqhmhGU5C8sXYKAut5YvG3d4r_V8UHjmdJM47jYQbD7g6cEeX5Czyd2Hbh8ZIApGfrPZH4g1R4GYSCXF5Ub8QXx68vXnuWFqpxxNuXc0HA7Oj6ETHksOCG-0ASlm1myau1n7lZ5O1icQko3EIOgAV0_S18c37mVh604LulhnMhsqsfsiyfMY_VPyaTgISyzf1OV-PhhcTOk0xr3oVYXN0DN8WIfTau0EEYT9KYKEi4cu_yLBUWWmi9M1mDOAa6YzC4Lv9wQYo-BJXPiKQArA_bpkdmxX6yRrkhNXluEDyXf8l-3DQaqLsN5pFwl7GgIGGcgdUYdekGo5mtNpftaUADydwMyE6pruS4K-8eMQKGUx5zoxGWlzFuGQYQyK5X1oL9q1zcUJxL7w8DmENQ7YE2E24d0UWBSgjZNoFDIMASTFAa8I_Fj1mDgq_4soZ2nH1enbXCndCHCkb6FKsa86akrGvtogjCj_djN-UrUX1II-eJqORJOtygElFWKVS_LJIBRf56GaANdXNmLaBge1Qyh9VaEUNtsgbfT8kt9tKtOZrDo6z-K7njwXm23Xo1XyeED4xf6yfKCzh_JXI_QLmPPw4ZXL8dyy6QfD6cOXhuOFDijbz5503SMZqQmqloJBMb55t9qXPws2CKr3TD7X71dflJEGMrppusVkUtCUwrTAgro-uW9e5y4rMcVG9dQBnp7zb2xqYlDP6rlcRJQHZ17poHWHBBhWhd97LSwU1yRERvMhVgtd9vlZ8PAtjGiZHisikn8DDv_NgKXMxrGJsdh6JWFm5zL9AY67Z6GqwE0BEp0VKs-xsWYsnVdlm)

---

### 2.3. Diagrama de Classes de Projeto Completo
O Diagrama de Classes de Projeto reflete todas as classes, atributos, visibilidades, relacionamentos (herança/polimorfismo em `Refeicao`, composição em `Pedido` e `ItemPedido`, agregação em `Cardapio`) e assinaturas de métodos implementados no código Java.

![Diagrama de Classes de Projeto](https://www.plantuml.com/plantuml/png/fLZFRjis6B_dAOZqecvprs8t8J2gscuN88cDsCrXbuAM69Se9ReavGtj-ZGx33tiAV9Y-qXA54dHIThsKeVw_lw-l-HBgR1GRSrEv0VQxB70DThYyiDEyBQfPfnnWPwyDlyyYf9XAGkb1DssYfoNl5dJJmGzzqXgtl3olU0rGKgqnFjIaLlSClMQDyfmlVZjv3sj22gfA1avEI5DMwCL4PHNjAGLXa-VJn1QBowBg-82VbqkhjRmuqj7kbPOjRAGaZRmGs13NRnvMrpFYwlvyjsgU5C0osQfZpVdDqN4kI8LhRZXMbo-MrmKhvRNnQmmvAlhvKqnNyOSU8ThqYZBj5fSpK7yGjE_tIolp__G70XT5SjttW68CB2X3M7Oi_RixBK0A0WLU3er0dz6aZDm7I9J0BoDeYKkCLzVhhEIi9PXaOCXWZQxfpawS5eP7WZ2BHNrWpo_06L5T_oykUL0Nl6KC4aOAIbli5WntF35If1R8aXJKYmpMfd3GI2Za4MQ94SNyFFCeouOrKXXCVN5qwPaBHNNG0PsyYjkOm2I-wD1-4TLaHoT0q8x8dmXWkn0cS3YWfUOBHe51pY3VE5oqLIWlmGfbtZlyu1qrO9JVG27E6GGNY8ylOgg4BO3PYORxmL_qHoeGJtG-XVTKh4Gmdm1nHBlI9sIOoaDl79EvPutz42eJ4YROL7XFULPYHLcVCSxx7i0fpeiDLMaYrK2GF0RNFg4nIii1CIFxmIHacSIiufV4uWfy2GvhGb0qjPy1KNjyCo4ESlH06p2z0uidPzjQLJk1LUyX6upmBqNv40bvbrWZwEbSHqCE8QkAx_bdWZ84O41GOLvelucg86svUXwIHQpLd6XCTi838h0XMo_ov7J3-fUSSu8RWQDCoLOKF00W1ASCIB65JypnVb0hTjKF4vxNuttvjaw1ANGCOOg-F7QnfKhuaVLS_VByC9e09D4NxwFgsd87Pr4NbL_LosFmzOLbdM14saY1r4h5NH6bokY_nmNe37kbZBTebPS12tqiQWc96vRMM9n3yJ0rXzvpe1pS70Eew4VU4blg2Rez09nRMcdVMGpkeU8kVCedQ0Dbnhd3GVam6MDIkQ5s5a3qrs21kFlR7q3fWmdnDN4Py08vjWN10tf46GfbiSwZEDnhKQHjkAW91jr0Yi1240_f9f9Y0682b3WfkedA2elSmPg3ZpqtoctCG84PfOnKSjEUTzMxCmMMOJf0MQbPlskz0dzjUt2wxuflstZ23pjZ9_3HA1D-Ac26laTUgGPUnemI84vLcG3HXW2xPP6IaTigFH9Nu3702m5xTjR0hkH8tvJp1xN-a1FiwFjXPcH6sTbbke4ANWVp1azGqAiY0Itl4Br5EYUUqoY9s8aS--loNcuDLkbK1-WSaxZ07niSQViUcXWKOGuW3xdxPQHP7fhe-E10V2Pl-CgwoRVoC7Hu7TfDOCKC62vfEeOx5gm4X08gZElMmz2CcEzwKEU2nCapVwUZ-uCYUpBi5Uai8wmphEdVki9IhIVK1bfSjJ_4Mo9NN-ySSRfTFCGTXkPjIzh-86lZvWSRd8qR91FWwK5GgeRI8UqNkRzpMhS6Ds0k3_3TPGM36-vI0KgXDgAJC1iFvoRHSJ0uL5YdShw4g8dJYQ6kHPj4KTNNN-twDg3BNYNyzaZE34awQ6tT8pMC0vJY0rr5fQNRBVA6vEXnYWJZtl-r9_6GOwjG_d9CTpV8HwCj6qpV4rgtE1e2jgCZJkvRH4pNkzrRkehp7UkF60itkfhNgdiiuE3Ocprax1VFedxvHED3gplE8Bx0ExTqi7UBRNRuQDj3cPOR-uNnBUAwB5fspxiasIdjNlLwOqOh7HF0z5xp8vrIWBrxOYYGI3v6u7hsBLlCA4ejVVD--vf8sK2v1B-KJLhlXMa9Z8v3Zx1sbwKRQd7lG_gDyZl6szAFApp-axNYd3SXDU5RWsgzumO98BpBQOY9Wrk4kQelOqMg7tGZwFoJbvl-h-3-zvYbTvFt7lKGuKS3_LXWtFtsTGM5_NoNbtAcV7WXSjecIDxsvu9w5JcbXmAyH-lpFrQNssIZptNf6nbOcO5ybCu98AisyCcl1hwoocvBsZVSyKCRFG3EzSPOBz60OuU2oUJQVoSa2C2opT6i9tV_LUtZ4iqFObeD5lyxf6xDmVtg77txzq_VCpzx1aZjshgtPTo21WN5MdmSUhnRID7jD6FIj0zVxMEfxW5tRq7ThiIQqMDR9bAabRypsQA0YnsNNk-HxARUlSBTzJnAq1kXzjnW-BRRQxdfpb1f4RwP7foCe1v-k8K_QGZTFhYsREVJfF0TN1rLo7TdK16AC98U6ua18W8OWPqI6_fFAN9AuuEcBb53GOReQUEzzJ5IP9TIvoI4PdhoZfTzThP6Z12-WY8Rga2-BYKBHqJUouFBH38uRUULThgJeOd-ZJr5f8Zs6pKtLTjKU9pR9ctykK8xqIxrn1vfxxhRb_9aGLv8WaoaBfCr6JScPV8E8V0-6C70FVCypHohR3KWN67fu-A_DrNCmCnD9K3OLt63KBE_fvCegKb-XYk4z57jmH0X5paVD32TfuZO8R_hHLfZd5_wziQnCDcmqlIL6tD_WS0)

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
MR-2026-7572;(11) 99876-5432;PLANO_SEM_5;Plano Semanal Compacto (5 refeicoes);149.90;ATIVA;APROVADO;AUTORIZADO;17/11/2026;Rua da Consolacao, 930 (Bloco B) - Consolacao, Sao Paulo/SP - CEP: 01302-907
```

**Exemplo de registros gravados em `dados/itens_pedido.csv`:**
```csv
PROTOCOLO_ASSINATURA;ID_PEDIDO;ID_REFEICAO;NOME_REFEICAO;CATEGORIA;QUANTIDADE
MR-2026-7572;4170;REF01;File Mignon Grelhado ao Molho de Ervas;Prato Principal [Proteina: Carne Bovina, 350g, 420 kcal];2
MR-2026-7572;4170;REF02;Frango Grelhado com Crosta de Gergelim;Prato Principal [Proteina: Peito de Frango, 320g, 380 kcal];2
MR-2026-7572;4170;REF06;Mousse de Cacau 70% com Chia;Sobremesa [Zero Acucar, 140 kcal];1
```

---

## 5. Evidência de Execução (Fluxo Principal e Fluxos Alternativos)

Ao executar a classe `minharefeicao.Main`, o console rastreia passo a passo cada mensagem enviada no Diagrama de Sequência (`[Seq 1]` a `[Seq 62]` no Fluxo Principal, numerados exatamente como as mensagens do Diagrama de Sequência, e `[Seq FA1]` / `[Seq FA2]` / `[Seq FA3]` nos Fluxos Alternativos):

### 5.1. Saída do Fluxo Principal (Passos 1 a 62 + Persistência CSV)
```text
>>> INICIANDO SIMULACAO DO FLUXO PRINCIPAL (CENARIO: ASSINAR PLANO DE REFEICOES) <<<

[Seq 1: Ator -> viewAssinatura.solicitarAutenticacaoSMS] Celular: (11) 99876-5432
  [Seq 2: ctrlAssinatura.solicitarCodigoSMS] Iniciando solicitacao de codigo SMS...
  [Seq 3: a:Assinante.buscarPorCelular] Assinante localizado/inicializado para o celular (11) 99876-5432
  [Seq 4: <<create>> c:CodigoConfirmacao] Codigo SMS '123456' gerado para (11) 99876-5432
  [Seq 6: viewAssinatura.confirmarEnvioSMS] TELA: Codigo SMS enviado! Verifique seu celular.

[Seq 7: Ator -> viewAssinatura.confirmarAutenticacaoSMS] Codigo inserido: 123456
  [Seq 8: ctrlAssinatura.validarCodigoSMS] Validando codigo informado...
  [Seq 9: c:CodigoConfirmacao.validar] Tentativa 1/3 -> validado = true
  [Seq 11: a:Assinante.autenticar] Assinante autenticado com sucesso (ativo = true)
  [Seq 13: viewAssinatura.exibirPlanosDisponiveis] TELA: Autenticacao concluida! Planos disponiveis:
     -> [PLANO_SEM_5] Plano Semanal Compacto (5 refeicoes) - R$ 149.90
     -> [PLANO_SEM_10] Plano Semanal Completo (10 refeicoes) - R$ 279.90
     -> [PLANO_MEN_20] Plano Mensal Fit (20 refeicoes) - R$ 499.90

[Seq 14: Ator -> viewAssinatura.selecionarPlanoEPreferencias] Plano: PLANO_SEM_5 | Preferencias: [Low Carb, Proteico]
  [Seq 15: ctrlAssinatura.iniciarAssinatura] Coordenando criacao da assinatura e filtro de cardapio...
  [Seq 16: a:Assinante.vincularPreferencias] Preferencias vinculadas: [Low Carb, Proteico]
  [Seq 17: pl:Plano.buscarPlano] Plano selecionado: Plano Semanal Compacto (5 refeicoes) | Limite: 5 refeicoes | R$ 149.90
  [Seq 18: <<create>> as:Assinatura.criar] Criando Assinatura para o celular (11) 99876-5432
  [Seq 19: <<create>> pe:Pedido.criarPedidoInicial] Pedido inicial criado com status EM_ELABORACAO
  [Seq 21: ca:Cardapio.buscarCompativeis] Consultando colecao de refeicoes do cardapio (Semana Atual - Nov/2026)...
  [Seq 22: :Refeicao(CatalogoRefeicoes).filtrarPorPreferencias] Percorrendo colecao de refeicoes...
  [Seq 23: r:Refeicao.verificarCompatibilidade] 6 refeicoes compativeis encontradas.
  [Seq 26: viewAssinatura.exibirCardapio] TELA: Cardapio personalizado carregado (Selecione ate 5 refeicoes):
     -> [REF01] File Mignon Grelhado ao Molho de Ervas | Prato Principal [Proteina: Carne Bovina, 350g, 420 kcal]
     -> [REF02] Frango Grelhado com Crosta de Gergelim | Prato Principal [Proteina: Peito de Frango, 320g, 380 kcal]
     -> [REF03] Salmao Assado com Alecrim | Prato Principal [Proteina: Salmao, 300g, 460 kcal]
     -> [REF04] Mix de Brocolis, Couve-Flor e Cenoura no Vapor | Acompanhamento [Porcao: 180g, 110 kcal]
     -> [REF05] Pure de Mandioquinha Fit com Azeite Trufado | Acompanhamento [Porcao: 150g, 190 kcal]
     -> [REF06] Mousse de Cacau 70% com Chia | Sobremesa [Zero Acucar, 140 kcal]

[Seq 27: Ator -> viewAssinatura.incluirRefeicaoNoPedido] Refeicao: REF01 | Quantidade: 2
  [Seq 28: ctrlAssinatura.addRefeicao] Buscando refeicao na colecao e adicionando ao pedido...
  [Seq 29: :Refeicao(CatalogoRefeicoes).buscarRefeicao] Refeicao localizada: REF01 - File Mignon Grelhado ao Molho de Ervas
  [Seq 31: pe:Pedido.adicionarItem] Adicionando refeicao ao pedido...
  [Seq 32: <<create>> ip:ItemPedido.criar] Instanciando ItemPedido para 'File Mignon Grelhado ao Molho de Ervas' (qtde: 2)
  [Seq 33: ip:ItemPedido.calcularSubtotalPorcoes] Subtotal calculado: 2 porcao(oes)
  [Seq 35: :ItemPedido(ColecaoItensPedido).add] Item adicionado a colecao de itens do pedido.
  [Seq 36: pe:Pedido.validarLimiteRefeicoes] Total no pedido: 2/5 (Saldo restante: 3)
  [Seq 38: viewAssinatura.atualizarBarraProgresso] TELA: Barra de progresso atualizada! Refeicoes restantes para fechar o plano: 3

[Seq 27: Ator -> viewAssinatura.incluirRefeicaoNoPedido] Refeicao: REF02 | Quantidade: 2
  [Seq 28: ctrlAssinatura.addRefeicao] Buscando refeicao na colecao e adicionando ao pedido...
  [Seq 29: :Refeicao(CatalogoRefeicoes).buscarRefeicao] Refeicao localizada: REF02 - Frango Grelhado com Crosta de Gergelim
  [Seq 31: pe:Pedido.adicionarItem] Adicionando refeicao ao pedido...
  [Seq 32: <<create>> ip:ItemPedido.criar] Instanciando ItemPedido para 'Frango Grelhado com Crosta de Gergelim' (qtde: 2)
  [Seq 33: ip:ItemPedido.calcularSubtotalPorcoes] Subtotal calculado: 2 porcao(oes)
  [Seq 35: :ItemPedido(ColecaoItensPedido).add] Item adicionado a colecao de itens do pedido.
  [Seq 36: pe:Pedido.validarLimiteRefeicoes] Total no pedido: 4/5 (Saldo restante: 1)
  [Seq 38: viewAssinatura.atualizarBarraProgresso] TELA: Barra de progresso atualizada! Refeicoes restantes para fechar o plano: 1

[Seq 27: Ator -> viewAssinatura.incluirRefeicaoNoPedido] Refeicao: REF06 | Quantidade: 1
  [Seq 28: ctrlAssinatura.addRefeicao] Buscando refeicao na colecao e adicionando ao pedido...
  [Seq 29: :Refeicao(CatalogoRefeicoes).buscarRefeicao] Refeicao localizada: REF06 - Mousse de Cacau 70% com Chia
  [Seq 31: pe:Pedido.adicionarItem] Adicionando refeicao ao pedido...
  [Seq 32: <<create>> ip:ItemPedido.criar] Instanciando ItemPedido para 'Mousse de Cacau 70% com Chia' (qtde: 1)
  [Seq 33: ip:ItemPedido.calcularSubtotalPorcoes] Subtotal calculado: 1 porcao(oes)
  [Seq 35: :ItemPedido(ColecaoItensPedido).add] Item adicionado a colecao de itens do pedido.
  [Seq 36: pe:Pedido.validarLimiteRefeicoes] Total no pedido: 5/5 (Saldo restante: 0)
  [Seq 38: viewAssinatura.atualizarBarraProgresso] TELA: Barra de progresso atualizada! Refeicoes restantes para fechar o plano: 0

[Seq 39: Ator -> viewAssinatura.registrarLocalEntrega] CEP: 01302-907
  [Seq 40: ctrlAssinatura.definirEnderecoEntrega] Instanciando e vinculando endereco...
  [Seq 41: <<create>> en:Endereco.criar] Instanciando endereco de entrega...
  [Seq 42: en:Endereco.validarCEP] CEP 01302-907 validado = true
  [Seq 44: as:Assinatura.vincularEndereco] Endereco vinculado: Rua da Consolacao, 930 (Bloco B) - Consolacao, Sao Paulo/SP - CEP: 01302-907
  [Seq 45: as:Assinatura.calcularValorTotal] Valor total apurado: R$ 149.90
  [Seq 46: as:Assinatura.atualizarStatus] Status da Assinatura: AGUARDANDO_PAGAMENTO
  [Seq 47: viewAssinatura.exibirResumoParaPagamento] TELA DE RESUMO:
     Plano: Plano Semanal Compacto (5 refeicoes)
     Total de Porcoes no Pedido: 5
     Endereco: Rua da Consolacao, 930 (Bloco B) - Consolacao, Sao Paulo/SP - CEP: 01302-907
     Status da Assinatura: AGUARDANDO_PAGAMENTO
     Valor Total a Pagar: R$ 149.90

[Seq 48: Ator -> viewAssinatura.efetuarPagamentoAssinatura] Titular: GIOVANI O CESTARI | Final Cartao: 8899
  [Seq 49: ctrlAssinatura.processarPagamento] Processando pagamento da assinatura...
  [Seq 50: <<create>> cc:CartaoCredito.criar] Instanciando CartaoCredito do titular GIOVANI O CESTARI
  [Seq 51: cc:CartaoCredito.validarDadosCartao] Dados formais do cartao validados = true
  [Seq 53: <<create>> pg:Pagamento.criar] Pagamento criado no valor de R$ 149.90 (Status: PENDENTE)
  [Seq 55: opCartao:OperadoraCartao.autorizarTransacao] Consultando Operadora Visa/Mastercard Gateway para R$ 149.90 -> autorizado = true
  [Seq 57: pg:Pagamento.confirmarAutorizacao] Status do Pagamento atualizado para: AUTORIZADO
  [Seq 58: pe:Pedido.aprovarPedido] Status do Pedido atualizado para: APROVADO
  [Seq 59: as:Assinatura.ativarAssinatura] Status da Assinatura atualizado para: ATIVA
  [Seq 60: as:Assinatura.gerarProtocoloEPrevisaoEntrega] Protocolo MR-2026-7572 | Previsao 1a Entrega: 17/11/2026
  [Seq 61: PersistenciaCSV.salvarAssinatura] Dados persistidos com sucesso em 'dados/assinaturas.csv' e 'dados/itens_pedido.csv'!
  [Seq 62: viewAssinatura.exibirConfirmacaoSucesso] TELA DE SUCESSO:
     ================================================================
     ASSINATURA CONFIRMADA E ATIVA!
     Protocolo Gerado: MR-2026-7572
     Previsao da 1a Entrega: 17/11/2026
     ================================================================
```

### 5.2. Saída dos Fluxos Alternativos (FA1: SMS Inválido/Limite de Tentativas, FA2: Limite de Refeições do Plano e FA3: Cartão Recusado)
```text
--- [FLUXO ALTERNATIVO FA1: Codigo SMS Invalido e Bloqueio por Limite de Tentativas] ---

[Seq 1: Ator -> viewAssinatura.solicitarAutenticacaoSMS] Celular: (11) 91234-5678
  [Seq 2: ctrlAssinatura.solicitarCodigoSMS] Iniciando solicitacao de codigo SMS...
  [Seq 3: a:Assinante.buscarPorCelular] Assinante localizado/inicializado para o celular (11) 91234-5678
  [Seq 4: <<create>> c:CodigoConfirmacao] Codigo SMS '123456' gerado para (11) 91234-5678
  [Seq 6: viewAssinatura.confirmarEnvioSMS] TELA: Codigo SMS enviado! Verifique seu celular.

[Seq 7: Ator -> viewAssinatura.confirmarAutenticacaoSMS] Codigo inserido: 000000
  [Seq 8: ctrlAssinatura.validarCodigoSMS] Validando codigo informado...
  [Seq 9: c:CodigoConfirmacao.validar] Tentativa 1/3 -> validado = false
  [Seq FA1: viewAssinatura.exibirErroSMS] TELA (ALERTA SMS): Codigo invalido (Tentativa 1/3). Tente novamente.

[Seq 7: Ator -> viewAssinatura.confirmarAutenticacaoSMS] Codigo inserido: 999999
  [Seq 8: ctrlAssinatura.validarCodigoSMS] Validando codigo informado...
  [Seq 9: c:CodigoConfirmacao.validar] Tentativa 2/3 -> validado = false
  [Seq FA1: viewAssinatura.exibirErroSMS] TELA (ALERTA SMS): Codigo invalido (Tentativa 2/3). Tente novamente.

[Seq 7: Ator -> viewAssinatura.confirmarAutenticacaoSMS] Codigo inserido: 111111
  [Seq 8: ctrlAssinatura.validarCodigoSMS] Validando codigo informado...
  [Seq 9: c:CodigoConfirmacao.validar] Tentativa 3/3 -> validado = false
  [Seq FA1: viewAssinatura.exibirErroSMS] TELA (ALERTA SMS): Limite maximo de 3 tentativas excedido! Solicite um novo codigo SMS.

--- [FLUXO ALTERNATIVO FA2: Quantidade de Refeicoes Incompativel com o Plano] ---

[Seq 1: Ator -> viewAssinatura.solicitarAutenticacaoSMS] Celular: (11) 95555-1234
  [Seq 2: ctrlAssinatura.solicitarCodigoSMS] Iniciando solicitacao de codigo SMS...
  [Seq 3: a:Assinante.buscarPorCelular] Assinante localizado/inicializado para o celular (11) 95555-1234
  [Seq 4: <<create>> c:CodigoConfirmacao] Codigo SMS '123456' gerado para (11) 95555-1234
  [Seq 6: viewAssinatura.confirmarEnvioSMS] TELA: Codigo SMS enviado! Verifique seu celular.

[Seq 7: Ator -> viewAssinatura.confirmarAutenticacaoSMS] Codigo inserido: 123456
  [Seq 8: ctrlAssinatura.validarCodigoSMS] Validando codigo informado...
  [Seq 9: c:CodigoConfirmacao.validar] Tentativa 1/3 -> validado = true
  [Seq 11: a:Assinante.autenticar] Assinante autenticado com sucesso (ativo = true)
  [Seq 13: viewAssinatura.exibirPlanosDisponiveis] TELA: Autenticacao concluida! Planos disponiveis:
     -> [PLANO_SEM_5] Plano Semanal Compacto (5 refeicoes) - R$ 149.90
     -> [PLANO_SEM_10] Plano Semanal Completo (10 refeicoes) - R$ 279.90
     -> [PLANO_MEN_20] Plano Mensal Fit (20 refeicoes) - R$ 499.90

[Seq 14: Ator -> viewAssinatura.selecionarPlanoEPreferencias] Plano: PLANO_SEM_5 | Preferencias: [Low Carb]
  [Seq 15: ctrlAssinatura.iniciarAssinatura] Coordenando criacao da assinatura e filtro de cardapio...
  [Seq 16: a:Assinante.vincularPreferencias] Preferencias vinculadas: [Low Carb]
  [Seq 17: pl:Plano.buscarPlano] Plano selecionado: Plano Semanal Compacto (5 refeicoes) | Limite: 5 refeicoes | R$ 149.90
  [Seq 18: <<create>> as:Assinatura.criar] Criando Assinatura para o celular (11) 95555-1234
  [Seq 19: <<create>> pe:Pedido.criarPedidoInicial] Pedido inicial criado com status EM_ELABORACAO
  [Seq 21: ca:Cardapio.buscarCompativeis] Consultando colecao de refeicoes do cardapio (Semana Atual - Nov/2026)...
  [Seq 22: :Refeicao(CatalogoRefeicoes).filtrarPorPreferencias] Percorrendo colecao de refeicoes...
  [Seq 23: r:Refeicao.verificarCompatibilidade] 5 refeicoes compativeis encontradas.
  [Seq 26: viewAssinatura.exibirCardapio] TELA: Cardapio personalizado carregado (Selecione ate 5 refeicoes):
     -> [REF01] File Mignon Grelhado ao Molho de Ervas | Prato Principal [Proteina: Carne Bovina, 350g, 420 kcal]
     -> [REF02] Frango Grelhado com Crosta de Gergelim | Prato Principal [Proteina: Peito de Frango, 320g, 380 kcal]
     -> [REF03] Salmao Assado com Alecrim | Prato Principal [Proteina: Salmao, 300g, 460 kcal]
     -> [REF04] Mix de Brocolis, Couve-Flor e Cenoura no Vapor | Acompanhamento [Porcao: 180g, 110 kcal]
     -> [REF06] Mousse de Cacau 70% com Chia | Sobremesa [Zero Acucar, 140 kcal]

[Seq 27: Ator -> viewAssinatura.incluirRefeicaoNoPedido] Refeicao: REF01 | Quantidade: 3
  [Seq 28: ctrlAssinatura.addRefeicao] Buscando refeicao na colecao e adicionando ao pedido...
  [Seq 29: :Refeicao(CatalogoRefeicoes).buscarRefeicao] Refeicao localizada: REF01 - File Mignon Grelhado ao Molho de Ervas
  [Seq 31: pe:Pedido.adicionarItem] Adicionando refeicao ao pedido...
  [Seq 32: <<create>> ip:ItemPedido.criar] Instanciando ItemPedido para 'File Mignon Grelhado ao Molho de Ervas' (qtde: 3)
  [Seq 33: ip:ItemPedido.calcularSubtotalPorcoes] Subtotal calculado: 3 porcao(oes)
  [Seq 35: :ItemPedido(ColecaoItensPedido).add] Item adicionado a colecao de itens do pedido.
  [Seq 36: pe:Pedido.validarLimiteRefeicoes] Total no pedido: 3/5 (Saldo restante: 2)
  [Seq 38: viewAssinatura.atualizarBarraProgresso] TELA: Barra de progresso atualizada! Refeicoes restantes para fechar o plano: 2

[Seq 27: Ator -> viewAssinatura.incluirRefeicaoNoPedido] Refeicao: REF02 | Quantidade: 4
  [Seq 28: ctrlAssinatura.addRefeicao] Buscando refeicao na colecao e adicionando ao pedido...
  [Seq 29: :Refeicao(CatalogoRefeicoes).buscarRefeicao] Refeicao localizada: REF02 - Frango Grelhado com Crosta de Gergelim
  [Seq 31: pe:Pedido.adicionarItem] Adicionando refeicao ao pedido...
  [Seq 32: <<create>> ip:ItemPedido.criar] Instanciando ItemPedido para 'Frango Grelhado com Crosta de Gergelim' (qtde: 4)
  [Seq 33: ip:ItemPedido.calcularSubtotalPorcoes] Subtotal calculado: 4 porcao(oes)
  [Seq 35: :ItemPedido(ColecaoItensPedido).add] Item adicionado a colecao de itens do pedido.
  [Seq 36: pe:Pedido.validarLimiteRefeicoes] Total no pedido: 7/5 -> LIMITE DO PLANO EXCEDIDO
  [Seq FA2: :ItemPedido(ColecaoItensPedido).remover] Item removido: a selecao ultrapassava o limite do plano.
  [Seq FA2: viewAssinatura.exibirErroLimitePlano] TELA (ALERTA LIMITE): Quantidade acima do limite do plano (limite: 5 refeicoes; ainda disponiveis: 2). Ajuste sua selecao.

[Seq 27: Ator -> viewAssinatura.incluirRefeicaoNoPedido] Refeicao: REF02 | Quantidade: 2
  [Seq 28: ctrlAssinatura.addRefeicao] Buscando refeicao na colecao e adicionando ao pedido...
  [Seq 29: :Refeicao(CatalogoRefeicoes).buscarRefeicao] Refeicao localizada: REF02 - Frango Grelhado com Crosta de Gergelim
  [Seq 31: pe:Pedido.adicionarItem] Adicionando refeicao ao pedido...
  [Seq 32: <<create>> ip:ItemPedido.criar] Instanciando ItemPedido para 'Frango Grelhado com Crosta de Gergelim' (qtde: 2)
  [Seq 33: ip:ItemPedido.calcularSubtotalPorcoes] Subtotal calculado: 2 porcao(oes)
  [Seq 35: :ItemPedido(ColecaoItensPedido).add] Item adicionado a colecao de itens do pedido.
  [Seq 36: pe:Pedido.validarLimiteRefeicoes] Total no pedido: 5/5 (Saldo restante: 0)
  [Seq 38: viewAssinatura.atualizarBarraProgresso] TELA: Barra de progresso atualizada! Refeicoes restantes para fechar o plano: 0

--- [FLUXO ALTERNATIVO FA3: Pagamento Nao Autorizado pela Operadora de Cartao] ---

[Seq 1: Ator -> viewAssinatura.solicitarAutenticacaoSMS] Celular: (11) 91234-5678
  [Seq 2: ctrlAssinatura.solicitarCodigoSMS] Iniciando solicitacao de codigo SMS...
  [Seq 3: a:Assinante.buscarPorCelular] Assinante localizado/inicializado para o celular (11) 91234-5678
  [Seq 4: <<create>> c:CodigoConfirmacao] Codigo SMS '123456' gerado para (11) 91234-5678
  [Seq 6: viewAssinatura.confirmarEnvioSMS] TELA: Codigo SMS enviado! Verifique seu celular.

[Seq 7: Ator -> viewAssinatura.confirmarAutenticacaoSMS] Codigo inserido: 123456
  [Seq 8: ctrlAssinatura.validarCodigoSMS] Validando codigo informado...
  [Seq 9: c:CodigoConfirmacao.validar] Tentativa 1/3 -> validado = true
  [Seq 11: a:Assinante.autenticar] Assinante autenticado com sucesso (ativo = true)
  [Seq 13: viewAssinatura.exibirPlanosDisponiveis] TELA: Autenticacao concluida! Planos disponiveis:
     -> [PLANO_SEM_5] Plano Semanal Compacto (5 refeicoes) - R$ 149.90
     -> [PLANO_SEM_10] Plano Semanal Completo (10 refeicoes) - R$ 279.90
     -> [PLANO_MEN_20] Plano Mensal Fit (20 refeicoes) - R$ 499.90

[Seq 14: Ator -> viewAssinatura.selecionarPlanoEPreferencias] Plano: PLANO_SEM_5 | Preferencias: [Low Carb]
  [Seq 15: ctrlAssinatura.iniciarAssinatura] Coordenando criacao da assinatura e filtro de cardapio...
  [Seq 16: a:Assinante.vincularPreferencias] Preferencias vinculadas: [Low Carb]
  [Seq 17: pl:Plano.buscarPlano] Plano selecionado: Plano Semanal Compacto (5 refeicoes) | Limite: 5 refeicoes | R$ 149.90
  [Seq 18: <<create>> as:Assinatura.criar] Criando Assinatura para o celular (11) 91234-5678
  [Seq 19: <<create>> pe:Pedido.criarPedidoInicial] Pedido inicial criado com status EM_ELABORACAO
  [Seq 21: ca:Cardapio.buscarCompativeis] Consultando colecao de refeicoes do cardapio (Semana Atual - Nov/2026)...
  [Seq 22: :Refeicao(CatalogoRefeicoes).filtrarPorPreferencias] Percorrendo colecao de refeicoes...
  [Seq 23: r:Refeicao.verificarCompatibilidade] 5 refeicoes compativeis encontradas.
  [Seq 26: viewAssinatura.exibirCardapio] TELA: Cardapio personalizado carregado (Selecione ate 5 refeicoes):
     -> [REF01] File Mignon Grelhado ao Molho de Ervas | Prato Principal [Proteina: Carne Bovina, 350g, 420 kcal]
     -> [REF02] Frango Grelhado com Crosta de Gergelim | Prato Principal [Proteina: Peito de Frango, 320g, 380 kcal]
     -> [REF03] Salmao Assado com Alecrim | Prato Principal [Proteina: Salmao, 300g, 460 kcal]
     -> [REF04] Mix de Brocolis, Couve-Flor e Cenoura no Vapor | Acompanhamento [Porcao: 180g, 110 kcal]
     -> [REF06] Mousse de Cacau 70% com Chia | Sobremesa [Zero Acucar, 140 kcal]

[Seq 27: Ator -> viewAssinatura.incluirRefeicaoNoPedido] Refeicao: REF01 | Quantidade: 3
  [Seq 28: ctrlAssinatura.addRefeicao] Buscando refeicao na colecao e adicionando ao pedido...
  [Seq 29: :Refeicao(CatalogoRefeicoes).buscarRefeicao] Refeicao localizada: REF01 - File Mignon Grelhado ao Molho de Ervas
  [Seq 31: pe:Pedido.adicionarItem] Adicionando refeicao ao pedido...
  [Seq 32: <<create>> ip:ItemPedido.criar] Instanciando ItemPedido para 'File Mignon Grelhado ao Molho de Ervas' (qtde: 3)
  [Seq 33: ip:ItemPedido.calcularSubtotalPorcoes] Subtotal calculado: 3 porcao(oes)
  [Seq 35: :ItemPedido(ColecaoItensPedido).add] Item adicionado a colecao de itens do pedido.
  [Seq 36: pe:Pedido.validarLimiteRefeicoes] Total no pedido: 3/5 (Saldo restante: 2)
  [Seq 38: viewAssinatura.atualizarBarraProgresso] TELA: Barra de progresso atualizada! Refeicoes restantes para fechar o plano: 2

[Seq 27: Ator -> viewAssinatura.incluirRefeicaoNoPedido] Refeicao: REF04 | Quantidade: 2
  [Seq 28: ctrlAssinatura.addRefeicao] Buscando refeicao na colecao e adicionando ao pedido...
  [Seq 29: :Refeicao(CatalogoRefeicoes).buscarRefeicao] Refeicao localizada: REF04 - Mix de Brocolis, Couve-Flor e Cenoura no Vapor
  [Seq 31: pe:Pedido.adicionarItem] Adicionando refeicao ao pedido...
  [Seq 32: <<create>> ip:ItemPedido.criar] Instanciando ItemPedido para 'Mix de Brocolis, Couve-Flor e Cenoura no Vapor' (qtde: 2)
  [Seq 33: ip:ItemPedido.calcularSubtotalPorcoes] Subtotal calculado: 2 porcao(oes)
  [Seq 35: :ItemPedido(ColecaoItensPedido).add] Item adicionado a colecao de itens do pedido.
  [Seq 36: pe:Pedido.validarLimiteRefeicoes] Total no pedido: 5/5 (Saldo restante: 0)
  [Seq 38: viewAssinatura.atualizarBarraProgresso] TELA: Barra de progresso atualizada! Refeicoes restantes para fechar o plano: 0

[Seq 39: Ator -> viewAssinatura.registrarLocalEntrega] CEP: 01310-100
  [Seq 40: ctrlAssinatura.definirEnderecoEntrega] Instanciando e vinculando endereco...
  [Seq 41: <<create>> en:Endereco.criar] Instanciando endereco de entrega...
  [Seq 42: en:Endereco.validarCEP] CEP 01310-100 validado = true
  [Seq 44: as:Assinatura.vincularEndereco] Endereco vinculado: Av. Paulista, 1000 (Conj 101) - Bela Vista, Sao Paulo/SP - CEP: 01310-100
  [Seq 45: as:Assinatura.calcularValorTotal] Valor total apurado: R$ 149.90
  [Seq 46: as:Assinatura.atualizarStatus] Status da Assinatura: AGUARDANDO_PAGAMENTO
  [Seq 47: viewAssinatura.exibirResumoParaPagamento] TELA DE RESUMO:
     Plano: Plano Semanal Compacto (5 refeicoes)
     Total de Porcoes no Pedido: 5
     Endereco: Av. Paulista, 1000 (Conj 101) - Bela Vista, Sao Paulo/SP - CEP: 01310-100
     Status da Assinatura: AGUARDANDO_PAGAMENTO
     Valor Total a Pagar: R$ 149.90

[Seq 48: Ator -> viewAssinatura.efetuarPagamentoAssinatura] Titular: CLIENTE TESTE RECUSA | Final Cartao: 0000
  [Seq 49: ctrlAssinatura.processarPagamento] Processando pagamento da assinatura...
  [Seq 50: <<create>> cc:CartaoCredito.criar] Instanciando CartaoCredito do titular CLIENTE TESTE RECUSA
  [Seq 51: cc:CartaoCredito.validarDadosCartao] Dados formais do cartao validados = true
  [Seq 53: <<create>> pg:Pagamento.criar] Pagamento criado no valor de R$ 149.90 (Status: PENDENTE)
  [Seq 55: opCartao:OperadoraCartao.autorizarTransacao] Consultando Operadora Visa/Mastercard Gateway para R$ 149.90 -> autorizado = false
  [Seq FA3: pg:Pagamento.registrarRecusa] Status do Pagamento atualizado para: NAO_AUTORIZADO
  [Seq FA3: viewAssinatura.exibirErroPagamento] TELA (ERRO DE PAGAMENTO): Pagamento nao autorizado pela operadora. Informe outro cartao de credito.
```