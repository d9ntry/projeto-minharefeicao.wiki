```mermaid
classDiagram
    class Assinante {
        -celular: String
        -codigoSMS: String
    }

    class PlanoAssinatura {
        -nomePlano: String
        -preco: double
        -limiteRefeicoes: int
        -frequenciaEntrega: String
    }

    class PreferenciaAlimentar {
        -tipoDieta: String
        -restricoesAlergias: String
    }

    class Refeicao {
        -nomePrato: String
        -descricao: String
        -categoria: String
        -ehExtra: boolean
        -precoExtra: double
    }

    class PedidoPlano {
        -quantidadeItens: int
        -dataSelecao: Date
    }

    class EnderecoEntrega {
        -logradouro: String
        -numero: String
        -cep: String
        -bairro: String
    }

    class PagamentoCartao {
        -nomeTitular: String
        -numeroCartao: String
        -validade: String
        -cvv: String
    }

    class Assinatura {
        -numeroProtocolo: String
        -status: String
        -dataInicio: Date
    }

    Assinante "1" -- "0..*" Assinatura : possui >
    Assinatura "1" o-- "1" PlanoAssinatura : inclui >
    Assinatura "1" o-- "0..1" PreferenciaAlimentar : define >
    Assinatura "1" *-- "1" PedidoPlano : contem >
    PedidoPlano "1" o-- "1..*" Refeicao : seleciona >
    Assinatura "1" *-- "1" EnderecoEntrega : utiliza >
    Assinatura "1" *-- "1" PagamentoCartao : realiza >
```