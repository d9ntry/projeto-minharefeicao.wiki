### 1. Diagramas de Sequência de Projeto

## UC01 — Autenticar no Aplicativo (SMS)
<img width="829" height="625" alt="image" src="https://github.com/user-attachments/assets/df43c437-c562-45ef-a14f-5dcf7690c435" />

## UC02 — Montar Pedido e Selecionar Pratos
<img width="858" height="684" alt="image" src="https://github.com/user-attachments/assets/ba74c3b9-5d2f-4427-b5d0-9ee0911053bf" />

## UC03 — Processar Pagamento e Finalizar Assinatura
<img width="1082" height="526" alt="image" src="https://github.com/user-attachments/assets/bc10365d-a2e0-4961-aadb-4b763d632775" />


### 2. Diagrama de Classes de Projeto

@startuml

package "Camada de Dominio / Entidades" {

    class Assinante «Entidade» {
        - celular : String
        + getCelular() : String
        + ativarConta() : void
    }

    class CodigoVerificacao «Entidade» {
        - codigo : String
        - dataCriacao : Date
        - tentativas : int
        - foiValidado : boolean
        + validar(pin: String) : boolean
        + getPin() : String
    }

    class PlanoAssinatura «Entidade» {
        - nomePlano : String
        - preco : double
        - limiteRefeicoes : int
        - frequenciaEntrega : String
        + getLimiteRefeicoes() : int
    }

    class PreferenciaAlimentar «Entidade» {
        - tipoDieta : String
        - restricaoAlergia : String
    }

    class Refeicao «Entidade» {
        - nomePrato : String
        - descricao : String
        - categoria : String
        - ehExtra : boolean
        - precoExtra : double
        + getPrecoExtra() : double
    }

    class Cardapio «Entidade» {
        - dataAtualizacao : Date
        + getRefeicoesDisponiveis() : List<Refeicao>
    }

    class ItemPedido «Entidade» {
        - quantidade : int
        + getSubtotal() : double
    }

    class PedidoPlano «Entidade» {
        - dataSelecao : Date
        - quantidadeItensTotal : int
        + addItem(item: ItemPedido) : void
        + setPreferencias(list: List<PreferenciaAlimentar>) : void
        + validarLimiteExtrapolado(qtd: int) : boolean
        + calcularValorTotal() : double
    }

    class EnderecoEntrega «Entidade» {
        - logradouro : String
        - numero : String
        - cep : String
        - bairro : String
    }

    class CartaoCredito «Entidade» {
        - nomeTitular : String
        - numeroCartao : String
        - validade : String
        - cvv : String
    }

    class Pagamento «Entidade» {
        - valorTotal : double
        - dataPagamento : Date
        - codigoAutorizacao : String
        - status : String
    }

    class Assinatura «Entidade» {
        - numeroProtocolo : String
        - status : String
        - dataInicio : Date
        - dataPrimeiraEntrega : Date
        + gerarProtocoloEPrevisao() : String
    }
}

package "Camada de Servico e Repositorios" {

    class ColecaoAssinantes «Collection» {
        + buscarOuCriar(celular: String) : Assinante
    }

    class ctlAutenticacao «Controle» {
        + solicitarCodigo(celular: String) : void
        + validarPin(celular: String, pin: String) : boolean
    }

    class ctlPedido «Controle» {
        + iniciarPedido(planoId: String) : PedidoPlano
        + adicionarItem(refeicaoId: String, qtd: int) : void
    }

    class ctlAssinatura «Controle» {
        + finalizarContratacao(pedido: PedidoPlano, end: EnderecoEntrega, cartao: CartaoCredito) : Assinatura
    }

    class operadoraCartao «Fronteira» {
        + autorizarTransacao(cartao: CartaoCredito, valor: double) : String
    }
}

Assinante "1" -- "0..*" CodigoVerificacao : solicita >
Assinante "1" -- "0..*" Assinatura : possui >
ColecaoAssinantes "1" o-- "0..*" Assinante : gerencia >

Assinatura "1" *-- "1" PedidoPlano : compoe >
Assinatura "1" *-- "1" EnderecoEntrega : compoe >
Assinatura "1" *-- "1" Pagamento : realiza >
Assinatura "1" o-- "1" PlanoAssinatura : vincula >

PedidoPlano "1" *-- "1..*" ItemPedido : compoe >
ItemPedido "1" --> "1" Refeicao : referencia >

PedidoPlano "1" o-- "0..*" PreferenciaAlimentar : possui >
Cardapio "1" o-- "0..*" Refeicao : disponibiliza >

Pagamento "1" --> "1" CartaoCredito : utiliza >
operadoraCartao ..> CartaoCredito : processa >

@enduml