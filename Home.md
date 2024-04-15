# ESPECIFICAÇÃO CASO DE USO: ASSINAR SERVIÇO

![image](https://github.com/ErickGomes-Mack/FeiraEmCasa/assets/111097507/7ee32166-c7f6-448d-bffe-3d704bd3084a)


| Identificador      | UC001                                                                  |
| ------------------ | ---------------------------------------------------------------------- |
| Nome               | Assinar serviço de feira                                               |
| Atores             | Assinante  e Operadora deCartão                                        |
| Sumário            | Permitir que o Assinante realize a assinatura do serviço na plataforma |
| Complexidade       | Baixa                                                                  |
| Pré-condições      | Cadastro e login na plataforma realizado                               |
| Pós-condição       | Assinatura do serviço de Feira armazenada                              |
| Pontos de Inclusão | N/A                                                                    |
| Pontos de Extensão | N/A                                                                    |

# FLUXO PRINCIPAL 

| Ações do Ator      | Ações do Sistema                                                       |
| ------------------ | ---------------------------------------------------------------------- |
| 1.	O assinante clica em montar seu kit                |  2.	Sistema busca informações de produtos disponíveis 3.	Sistema exibe tela com os produtos e quantidades que podem ser escolhidas   |
|  4.	O assinante seleciona as quantidades de cada produto que deseja       |   5.	O sistema exibe um retorno visual de que as quantidades estão sendo adicionadas ao kit 6. O sistema exibe uma opção de finalizar o kit         |
|  7.	O assinante clica em finalizar e assinar | 8.	O sistema exibe um resumo dos itens do kit 9.	O sistema exibe o botão de confirmar e ir para pagamento |
|10.	O assinante confirma e vai para a tela de pagamento |	11.	O sistema exibe a tela para preenchimento das informações de cartão de crédito e endereço de recebimento |
|12.	O assinante preenche as informações de cartão de crédito e clica em assinar. | 13.	O sistema recebe as informações de cartão. 14.	O sistema envia as informações de cartão de crédito para a operadora de cartão. |
|15.	A operadora de cartão recebe as informações de compra 16.	A operadora valida as informações e envia a confirmação para o sistema	| 17.	O sistema recebe a validação da operadora de cartão 18.	O sistema exibe uma tela com a informação de compra confirmada 19.	O sistema exibe uma tela com a informação do status da assinatura |



# PROTOTIPAGEM 

## Tela início

![image](https://github.com/ErickGomes-Mack/FeiraEmCasa/assets/111097507/0e10ea1b-5bd7-49e8-900b-15adf0daef6a)

## Selecionando produtos

![image](https://github.com/ErickGomes-Mack/FeiraEmCasa/assets/111097507/e8b4798c-34f6-4836-8d20-3013f8e02397)

## Revisando kit 

![image](https://github.com/ErickGomes-Mack/FeiraEmCasa/assets/111097507/7117fd95-c14a-46a2-9043-effb8cae3da1)

## Dados de pagamento

![image](https://github.com/ErickGomes-Mack/FeiraEmCasa/assets/111097507/c674d278-3c51-4b5b-875d-ab7576bbdf1f)

## Status da assinatura

![image](https://github.com/ErickGomes-Mack/FeiraEmCasa/assets/111097507/b27340ed-11bb-4943-b740-2ec9e2821604)


# DIAGRAMA DE CLASSES DE DOMÍNIO

![Diagrama sem nome](https://github.com/ErickGomes-Mack/FeiraEmCasa/assets/111097507/fe95491e-0ede-4a12-8a0c-fea48da19992)


> [Erick Caua Ferreira Gomes](https://github.com/ErickGomes-Mack)
>também conhecido com Erickson, é estudante de Ciência da Computação na Universidade Presbiteriana Mackenzie. Atualmente, atua na área de Cybersegurança com foco em proteção e monitoria de banco de dados.
Seus maiores interesses são desconexos e envolvem arte em forma de música, design e redes de coputadores.



