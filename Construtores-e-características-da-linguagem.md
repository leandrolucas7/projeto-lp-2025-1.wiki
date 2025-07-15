### Construtores e Características da Linguagem Base (Rust)

Crabby se inspira em vários elementos fundamentais da linguagem Rust para a construção de sua mini linguagem. Abaixo, são apresentados os recursos de Rust que embasam a estrutura do Crabby, proporcionando um ambiente seguro e eficiente para os iniciantes.

* #### Tipos Primitivos

Rust oferece uma gama de tipos primitivos para representar dados de forma eficiente. Esses tipos são essenciais para a estruturação dos dados em Crabby, já que permitem que o desenvolvedor defina variáveis com tipos precisos.

##### Booleano
O tipo `bool` é utilizado para representar valores lógicos, com dois possíveis valores: `true` e `false`.

Exemplo:
```rust
let ligado: bool = true;
```

##### Numéricos
Rust suporta vários tipos numéricos com diferentes tamanhos e sinais. Esses tipos são essenciais para cálculos e manipulação de dados numéricos em Crabby.

* Inteiros sem sinal: u8, u16, u32, u64, u128.

* Inteiros com sinal: i8, i16, i32, i64, i128.

* Ponto flutuante: f32, f64.

Exemplo:

```rust
let idade: u32 = 23;
let peso: f32 = 62.2;
```


##### Textuais
Rust oferece dois tipos para trabalhar com texto: char para caracteres individuais e str para sequências de caracteres.

Exemplo:
```rust
let letra: char = 'p';
```
* #### Tipos Compostos
Tipos compostos em Rust permitem agrupar múltiplos valores. Eles são fundamentais para a organização e manipulação de dados mais complexos em Crabby.

##### Tuplas
As tuplas permitem armazenar múltiplos valores de diferentes tipos em uma única estrutura.

Exemplo:

```rust
let tupla: (f32, u32, char) = (5.2, 100, 'c');
```

##### Arrays
Arrays em Rust são usados para armazenar múltiplos valores de um mesmo tipo em uma coleção com tamanho fixo.

Exemplo:

```rust
let vogais: [char; 5] = ['a', 'e', 'i', 'o', 'u'];
```

* #### Tipos Definidos pelo Usuário
Rust permite a criação de tipos personalizados, como enum e struct, que são essenciais para a modelagem de dados mais complexos em Crabby.

##### Enum
Enums são usados para representar um valor que pode ser um de vários tipos possíveis.

Exemplo:

```rust
enum TipoVeiculo {
    Carro,
    Moto,
}
```

##### Struct
Structs são usadas para agrupar dados de tipos diferentes.

Exemplo:

```rust
struct Veiculo {
    tipo: TipoVeiculo,
    marca: String,
}
````
* #### Funções
Funções em Rust são declaradas com a palavra-chave fn. Elas podem receber parâmetros e retornar valores.

Exemplo:

```rust
fn soma(a: i32, b: i32) -> i32 {
    a + b
}
```

* #### Ponteiros e Referências
Rust permite o uso de ponteiros e referências para gerenciar a memória de forma segura. As referências em Rust são fundamentais para o empréstimo de dados.

Exemplo:

```rust
let n: i32 = 100;
let n_ptr: *const i32 = &n; // Ponteiro para n
```

* #### Mutabilidade
Em Rust, as variáveis são imutáveis por padrão. Se for necessário alterar o valor de uma variável, ela deve ser declarada com a palavra-chave mut.

Exemplo:

```rust 
let mut valor = 10;
valor = 12;
```

* #### Match
O comando match é uma poderosa estrutura de controle que compara um valor com padrões e executa um bloco de código dependendo do padrão correspondente.

Exemplo:
```rust
match veiculo {
    TipoVeiculo::Carro => println!("Etanol"),
    _ => println!("Outro"),
}
```

* #### Propriedade e Empréstimo (Ownership & Borrowing)
O sistema de propriedade (ownership) e empréstimo (borrowing) em Rust é essencial para garantir segurança de memória sem a necessidade de garbage collection. Em Rust, quando você passa um valor, você transfere sua propriedade para outro lugar ou empresta uma referência a ele.

Exemplo:
```rust
let vetor = vec![1, 2, 3];
mostra_vetor(&vetor); // Empréstimo: o vetor não perde a propriedade
```

* #### Lifetimes
Os lifetimes são usados para garantir que as referências em Rust sejam válidas durante um tempo de vida apropriado. Eles ajudam a evitar dangling references e erros de memória.

Exemplo:

```rust 

fn maior<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

```

### Para o Crabby
Esses recursos fundamentais de Rust formam a base sobre a qual Crabby é desenvolvido, garantindo que a mini linguagem seja segura e eficiente, aproveitando os princípios de Rust para ensinar programação de forma eficaz e acessível.
