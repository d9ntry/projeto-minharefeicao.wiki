# Projeto de Software - Minha Refeição (N2 - Entrega 4)

**Universidade Presbiteriana Mackenzie**  
**Disciplina:** Projeto de Software  
**Professora:** Ana Claudia Rossi  
**Aluno:** Lucas Oliveira | RA: 10736078

---

## 1. Vídeo Demonstrativo
* [Link para o vídeo explicativo (Execução Java, Rastreabilidade UML e Persistência CSV)](COLE_AQUI_O_LINK_DO_SEU_VIDEO)

---

## 2. Diagrama de Sequência Unificado (Revisado - Cenário: Assinar Plano de Refeições)
*Diagrama unificado contemplando o fluxo completo (Autenticação, Seleção de Plano/Pratos e Pagamento), objetos já instanciados e blocos alternativos (`alt`) de tratamento de exceções.*

```mermaid
sequenceDiagram
    autonumber
    actor Assinante
    participant tela as :telaSistema (Fronteira)
    participant ctlAuth as :ctlAutenticacao
    participant colAss as :ColecaoAssinantes
    participant gwSMS as :gatewaySMS
    participant ctlPed as :ctlPedido
    participant colCard as :ColecaoCardapio
    participant ctlAss as :ctlAssinatura
    participant opCartao as :operadoraCartao

    %% Etapa 1: Autenticação
    Assinante->>tela: informarCelular(celular)
    tela->>ctlAuth: solicitarCodigo(celular)
    ctlAuth->>colAss: buscarOuCriar(celular)
    colAss-->>ctlAuth: assinante
    create participant cod as :CodigoVerificacao
    ctlAuth->>cod: create()
    ctlAuth->>gwSMS: enviarSMS(celular, pin)
    gwSMS-->>ctlAuth: true
    ctlAuth-->>tela: exibirCampoPin()

    Assinante->>tela: informarPin(pin)
    tela->>ctlAuth: validarPin(celular, pin)
    ctlAuth->>cod: validar(pin)
    cod-->>ctlAuth: ehValido : boolean
    alt PIN válido e dentro do prazo
        ctlAuth->>colAss: salvarNoArquivo()
        ctlAuth-->>tela: exibirTelaPlanos()
    else PIN inválido ou expirado
        ctlAuth-->>tela: exibirErro("PIN invalido")
    end

    %% Etapa 2: Montagem do Pedido
    Assinante->>tela: selecionarPlano(planoId)
    tela->>ctlPed: iniciarPedido(planoId)
    ctlPed->>colCard: buscarPlano(planoId)
    colCard-->>ctlPed: plano
    create participant pedido as :PedidoPlano
    ctlPed->>pedido: create(plano)
    ctlPed-->>tela: planoConfirmado()

    Assinante->>tela: selecionarPreferencias(listaPref)
    tela->>ctlPed: definirPreferencias(listaPref)
    ctlPed->>pedido: setPreferencias(listaPref)
    ctlPed-->>tela: preferenciasRegistradas()

    Assinante->>tela: adicionarPrato(refeicaoId, qtd)
    tela->>ctlPed: adicionarItem(refeicaoId, qtd, aceitouExtra)
    ctlPed->>colCard: buscarRefeicao(refeicaoId)
    colCard-->>ctlPed: refeicao
    ctlPed->>pedido: validarLimiteExtrapolado(qtd)
    pedido-->>ctlPed: dentroDoLimite : boolean
    alt Dentro do limite ou extra autorizado
        create participant item as :ItemPedido
        ctlPed->>item: create(refeicao, qtd)
        ctlPed->>pedido: addItem(item)
        ctlPed-->>tela: atualizarContadorEValores()
    else Limite excedido sem autorização
        ctlPed-->>tela: exibirAlertaLimiteAtingido()
    end

    %% Etapa 3: Pagamento e Assinatura
    Assinante->>tela: finalizarAssinatura(endereco, dadosCartao)
    tela->>ctlAss: finalizarContratacao(assinante, pedido, end, cartao)
    ctlAss->>pedido: calcularValorTotal()
    pedido-->>ctlAss: valorTotal
    ctlAss->>opCartao: autorizarTransacao(cartao, valorTotal)
    opCartao-->>ctlAss: codAutorizacao
    alt Pagamento Aprovado (codAutorizacao != null)
        create participant pag as :Pagamento
        ctlAss->>pag: create(valorTotal, codAutorizacao, "APROVADO", cartao)
        create participant ass as :Assinatura
        ctlAss->>ass: create(assinante, pedido, end, pag)
        ctlAss->>ass: gerarProtocoloEPrevisao()
        ass-->>ctlAss: protocolo
        ctlAss-->>tela: confirmarSucesso(protocolo, dataEntrega, valorTotal)
    else Cartão Recusado
        ctlAss-->>tela: exibirErroPagamento("Transacao Recusada")
    end
```

---

## 3. Diagrama de Classes de Projeto (Rastreabilidade 1:1 com Java)
*Estrutura implementada seguindo o padrão arquitetural BCE (`fronteira`, `controle` e `entidade`).*

```mermaid
classDiagram
    class ctlAutenticacao {
        -Map~String, CodigoVerificacao~ codigosAtivos
        +solicitarCodigo(String celular) void
        +validarPin(String celular, String pin) boolean
    }
    class ctlPedido {
        -PedidoPlano pedidoAtual
        +iniciarPedido(String planoId) PedidoPlano
        +definirPreferencias(List~PreferenciaAlimentar~) void
        +buscarRefeicoes() void
        +adicionarItem(String refeicaoId, int qtd, boolean aceitouExtra) boolean
    }
    class ctlAssinatura {
        +finalizarContratacao(Assinante, PedidoPlano, EnderecoEntrega, CartaoCredito) Assinatura
        -persistirAssinaturaCSV(Assinatura) void
    }
    class ColecaoAssinantes {
        -Map~String, Assinante~ assinantes
        +buscarOuCriar(String celular) Assinante
        +salvarNoArquivo() void
    }
    class ColecaoCardapio {
        -Map~String, PlanoAssinatura~ planos
        +buscarPlano(String planoId) PlanoAssinatura
        +buscarRefeicao(String refeicaoId) Refeicao
        +getRefeicoesDisponiveis() List~Refeicao~
    }
    class Assinante {
        -String celular
        -boolean ativo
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
    class Assinatura {
        -String numeroProtocolo
        -String status
        -Date dataInicio
        -Date dataPrimeiraEntrega
        +gerarProtocoloEPrevisao() String
    }
    class PedidoPlano {
        -Date dataSelecao
        -int quantidadeItensTotal
        +addItem(ItemPedido) void
        +validarLimiteExtrapolado(int qtd) boolean
        +calcularValorTotal() double
    }
    class ItemPedido {
        -int quantidade
        +getSubtotal() double
    }
    class Refeicao {
        -String id
        -String nomePrato
        -String categoria
        -boolean ehExtra
        -double precoExtra
    }
    class PlanoAssinatura {
        -String id
        -String nomePlano
        -double preco
        -int limiteRefeicoes
    }
    class PreferenciaAlimentar {
        -String tipoDieta
        -String restricaoAlergia
    }
    class EnderecoEntrega {
        -String logradouro
        -String numero
        -String cep
        -String bairro
    }
    class Pagamento {
        -double valorTotal
        -Date dataPagamento
        -String codigoAutorizacao
        -String status
    }
    class CartaoCredito {
        -String nomeTitular
        -String numeroCartao
        -String validade
        -String cvv
    }
    class gatewaySMS {
        +enviarSMS(String celular, String pin) boolean
    }
    class operadoraCartao {
        +autorizarTransacao(CartaoCredito, double) String
    }

    ctlAutenticacao --> ColecaoAssinantes
    ctlAutenticacao --> gatewaySMS
    ctlAutenticacao ..> CodigoVerificacao
    ColecaoAssinantes "1" o-- "0..*" Assinante
    ctlPedido --> ColecaoCardapio
    ctlPedido --> PedidoPlano
    ColecaoCardapio "1" *-- "1..*" PlanoAssinatura
    ColecaoCardapio "1" o-- "0..*" Refeicao
    ctlAssinatura --> operadoraCartao
    ctlAssinatura ..> Assinatura
    Assinante "1" -- "0..*" Assinatura
    Assinatura "1" *-- "1" PedidoPlano
    Assinatura "1" *-- "1" EnderecoEntrega
    Assinatura "1" *-- "1" Pagamento
    Pagamento "1" --> "1" CartaoCredito
    PedidoPlano "1" --> "1" PlanoAssinatura
    PedidoPlano "1" *-- "1..*" ItemPedido
    PedidoPlano "1" o-- "0..*" PreferenciaAlimentar
    ItemPedido "1" --> "1" Refeicao
```