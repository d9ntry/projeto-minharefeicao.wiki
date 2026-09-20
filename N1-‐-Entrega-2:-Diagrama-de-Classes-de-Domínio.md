### Processo de Construção (Baseado no Material de Apoio)

A elaboração deste modelo seguiu o método simplificado orientado para a modelagem de domínio:

A elaboração deste modelo seguiu o método simplificado orientado para a modelagem de domínio:

1. **Substantivos Candidatos:** Identificação dos termos a partir do fluxo do protótipo e storyboard.
2. **Filtragem e Dicionário:** Eliminação de elementos de interface (Exemplo: Tela, Botão...) mantendo apenas as entidades de negócio do mundo real.
3. **Mapeamento de Relacionamentos:** Definição das conexões, verbos de associação, multiplicidades e semântica de Agregação/Composição.

---

### Diagrama de Classes de Domínio (UML)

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
### Especificação do Modelo e Dicionário de Classes

## Dicionário de Classes e Atributos

* **Assinante**: Representa o cliente do sistema.
  * **Atributos**: celular (identificador de acesso), codigoSMS (autenticação).
* **PlanoAssinatura**: Define as regras e valores do plano contratado.
  * **Atributos**: nomePlano, preco, limiteRefeicoes, frequenciaEntrega.
* **PreferenciaAlimentar**: Filtros de restrição alimentar selecionados pelo assinante.
  * **Atributos**: tipoDieta, restricoesAlergias.
* **Refeicao**: Prato individual do cardápio ou item extra.
  * **Atributos**: nomePrato, descricao, categoria, ehExtra, precoExtra.
* **PedidoPlano**: Agrupamento das refeições escolhidas para o ciclo.
  * **Atributos**: quantidadeItens, dataSelecao.
* **EnderecoEntrega**: Dados de destino do pedido.
  * **Atributos**: logradouro, numero, cep, bairro.
* **PagamentoCartao**: Dados do cartão para cobrança recorrente.
  * **Atributos**: nomeTitular, numeroCartao, validade, cvv.
* **Assinatura**: Entidade central que consolida a transação e gera o protocolo.
  * **Atributos**: numeroProtocolo, status, dataInicio.

## Detalhamento das Associações e Semântica

| Origem | Destino | Verbo / Sentido | Multiplicidade | Tipo de Relacionamento | Justificativa Semântica |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Assinante** | **Assinatura** | possui > | 1 : 0..* | Associação Simples | Um assinante pode ter zero ou várias assinaturas ao longo do tempo. |
| **Assinatura** | **PlanoAssinatura** | inclui > | 1 : 1 | Agregação (o--) | A assinatura vincula um plano existente. O plano existe independentemente da assinatura. |
| **Assinatura** | **PreferenciaAlimentar** | define > | 1 : 0..1 | Agregação (o--) | A indicação de preferências é opcional na assinatura. |
| **Assinatura** | **PedidoPlano** | contem > | 1 : 1 | Composição (*--) | O pedido de itens é exclusivo daquela assinatura. Se a assinatura for destruída, o pedido deixa de existir. |
| **PedidoPlano** | **Refeicao** | seleciona > | 1 : 1..* | Agregação (o--) | O pedido agrupa 1 ou mais refeições do catálogo global. |
| **Assinatura** | **EnderecoEntrega** | utiliza > | 1 : 1 | Composição (*--) | Registro do endereço atrelado ao contrato específico da assinatura. |
| **Assinatura** | **PagamentoCartao** | realiza > | 1 : 1 | Composição (*--) | Dados de cobrança associados diretamente à assinatura efetuada. |