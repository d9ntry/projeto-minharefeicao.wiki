### 1. Diagramas de Sequência de Projeto

## UC01 — Autenticar no Aplicativo (SMS)
<img width="829" height="625" alt="image" src="https://github.com/user-attachments/assets/df43c437-c562-45ef-a14f-5dcf7690c435" />

## UC02 — Montar Pedido e Selecionar Pratos
<img width="858" height="684" alt="image" src="https://github.com/user-attachments/assets/ba74c3b9-5d2f-4427-b5d0-9ee0911053bf" />

## UC03 — Processar Pagamento e Finalizar Assinatura
<img width="1082" height="526" alt="image" src="https://github.com/user-attachments/assets/bc10365d-a2e0-4961-aadb-4b763d632775" />


### 2. Diagrama de Classes de Projeto

```mermaid
classDiagram

    namespace Camada_de_Dominio_Entidades {
        class Assinante {
            -String celular
            +getCelular() String
            +ativarConta() void
        }

        class CodigoVerificacao {
            -String codigo
            -Date dataCriacao
            -int tentativas
            -boolean foiValidado
            +validar(String pin) boolean
            +getPin() String
        }

        class PlanoAssinatura {
            -String nomePlano
            -double preco
            -int limiteRefeicoes
            -String frequenciaEntrega
            +getLimiteRefeicoes() int
        }

        class PreferenciaAlimentar {
            -String tipoDieta
            -String restricaoAlergia
        }

        class Refeicao {
            -String nomePrato
            -String descricao
            -String categoria
            -boolean ehExtra
            -double precoExtra
            +getPrecoExtra() double
        }

        class Cardapio {
            -Date dataAtualizacao
            +getRefeicoesDisponiveis() List~Refeicao~
        }

        class ItemPedido {
            -int quantidade
            +getSubtotal() double
        }

        class PedidoPlano {
            -Date dataSelecao
            -int quantidadeItensTotal
            +addItem(ItemPedido item) void
            +setPreferencias(List~PreferenciaAlimentar~ list) void
            +validarLimiteExtrapolado(int qtd) boolean
            +calcularValorTotal() double
        }

        class EnderecoEntrega {
            -String logradouro
            -String numero
            -String cep
            -String bairro
        }

        class CartaoCredito {
            -String nomeTitular
            -String numeroCartao
            -String validade
            -String cvv
        }

        class Pagamento {
            -double valorTotal
            -Date dataPagamento
            -String codigoAutorizacao
            -String status
        }

        class Assinatura {
            -String numeroProtocolo
            -String status
            -Date dataInicio
            -Date dataPrimeiraEntrega
            +gerarProtocoloEPrevisao() String
        }
    }

    namespace Camada_de_Servico_e_Repositorios {
        class ColecaoAssinantes {
            +buscarOuCriar(String celular) Assinante
        }

        class ctlAutenticacao {
            +solicitarCodigo(String celular) void
            +validarPin(String celular, String pin) boolean
        }

        class ctlPedido {
            +iniciarPedido(String planoId) PedidoPlano
            +adicionarItem(String refeicaoId, int qtd) void
        }

        class ctlAssinatura {
            +finalizarContratacao(PedidoPlano pedido, EnderecoEntrega end, CartaoCredito cartao) Assinatura
        }

        class operadoraCartao {
            +autorizarTransacao(CartaoCredito cartao, double valor) String
        }
    }

    %% Relacionamentos e Multiplicidades Corrigidos
    Assinante "1" -- "0..*" CodigoVerificacao : solicita
    Assinante "1" -- "0..*" Assinatura : possui
    ColecaoAssinantes "1" o-- "0..*" Assinante : gerencia

    Assinatura "1" *-- "1" PedidoPlano : compoe
    Assinatura "1" *-- "1" EnderecoEntrega : compoe
    Assinatura "1" *-- "1" Pagamento : realiza
    Assinatura "1" o-- "1" PlanoAssinatura : vincula

    PedidoPlano "1" *-- "1..*" ItemPedido : compoe
    ItemPedido "1" --> "1" Refeicao : referencia

    PedidoPlano "1" o-- "0..*" PreferenciaAlimentar : possui
    Cardapio "1" o-- "0..*" Refeicao : disponibiliza

    Pagamento "1" --> "1" CartaoCredito :