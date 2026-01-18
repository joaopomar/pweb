**Powerpoint2 - Resumo de C#**

## Top Level Statements

- Apareceram na **versão 9 do C#** (.NET 5+)
- Permitem escrever código sem o "esqueleto" tradicional (namespace, classe Program, método Main)
- Ideal para **scripts**, protótipos rápidos ou programas simples

**Antes (código tradicional):**
```csharp
using System;

namespace MeuPrograma
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Olá Mundo!");
        }
    }
}
```

**Agora (com top level statements):**
```csharp
Console.WriteLine("Olá Mundo!");
```

> 💡 **Nota:** Só pode haver um ficheiro com top level statements por projeto. O compilador gera automaticamente a classe Program e o método Main por trás.

## Interpolação de Strings

- Desde o **C# 6**, podemos usar o símbolo `$` antes das aspas para criar **interpolated strings**
- Permite inserir variáveis e expressões diretamente dentro da string usando `{}`
- Muito mais legível do que concatenação com `+` ou `String.Format()`

**Exemplos:**
```csharp
string nome = "Maria";
int idade = 22;

// Forma antiga (concatenação)
string msg1 = "A " + nome + " tem " + idade + " anos.";

// Forma antiga (String.Format)
string msg2 = String.Format("A {0} tem {1} anos.", nome, idade);

// Forma moderna (interpolação) ✨
string msg3 = $"A {nome} tem {idade} anos.";

// Também aceita expressões!
string msg4 = $"Daqui a 5 anos, {nome} terá {idade + 5} anos.";
```

> 💡 **Dica:** Podes combinar `$` com `@` para ter interpolação E verbatim strings: `$@"C:\Users\{nome}"`

## Carácter @ (Verbatim Strings)

- O `@` antes das aspas cria uma **verbatim string** (string literal)
- Ignora as sequências de escape como `\n`, `\t`, `\\`
- Muito útil para **caminhos de ficheiros** e **queries SQL**

### Problema com caminhos normais:
```csharp
// Sem @, precisas de escapar cada \ com outra \
string caminho = "C:\\myfolder\\myfile.txt";
```

### Solução com @:
```csharp
// Com @, escreves o caminho tal como é!
string caminho = @"C:\myfolder\myfile.txt";
```

### Quebras de linha automáticas:
```csharp
// A string mantém EXATAMENTE a formatação que escreves
string texto = @"Olá querida!
    Esta é uma mensagem
    com várias linhas
    sem precisar de \n!";
```

### Útil para SQL Queries:
```csharp
string query = @"
    SELECT Nome, Idade
    FROM Alunos
    WHERE Curso = 'Informática'
    ORDER BY Nome";
```

> 💡 **Nota:** Para incluir aspas dentro de uma verbatim string, usa aspas duplas: `@"Ela disse ""Olá"""`

## Operadores Especiais para Null

### 1. Operador Condicional Nulo `?.` (Null Conditional Operator)

- Introduzido no **C# 6**
- Verifica automaticamente se o objeto é `null` antes de aceder à propriedade/método
- Se for `null`, retorna `null` em vez de lançar `NullReferenceException`

**Sem o operador (código antigo):**
```csharp
string nome = null;
if (aluno != null)
{
    nome = aluno.Nome;
}
```

**Com o operador (código limpo):**
```csharp
// Se aluno for null, nome também será null (sem exceção!)
string nome = aluno?.Nome;

// Podes encadear vários
string cidade = aluno?.Morada?.Cidade;
```

**Exemplo prático:**
```csharp
Aluno aluno = null;

// Isto NÃO dá erro! Simplesmente não imprime nada
Console.WriteLine($"Nome: {aluno?.Nome}");
Console.WriteLine($"Curso: {aluno?.Curso}");
```

- Não é preciso verificar se Nome e Curso é nulo, pois o operador faz isso por nós, e não lança exceção.

### 2. Operador Null-Coalescing `??`

- Fornece um **valor por omissão** quando o operando da esquerda é `null`
- Lê-se como: "usa isto, **ou se for null**, usa aquilo"

**Sintaxe:** `valorPossívelNull ?? valorPorOmissão`

```csharp
string nome = null;
string resultado = nome ?? "Nome não definido";
// resultado = "Nome não definido"

DateTime? data = null;
DateTime dataFinal = data ?? DateTime.Now;
// dataFinal = data atual

// Podes encadear vários ??
string valor = a ?? b ?? c ?? "padrão";
```

**Também existe `??=` (Null-Coalescing Assignment) - C# 8+:**
```csharp
string nome = null;
nome ??= "Valor padrão";  // Atribui só se nome for null
// É equivalente a: if (nome == null) nome = "Valor padrão";
```

### 3. Operador Null Forgiving `!` (Null Suppression)

- Usado para "dizer ao compilador": *"Eu sei que isto não é null, confia em mim!"*
- **Suprime avisos** do compilador sobre possíveis valores null
- ⚠️ **CUIDADO:** Usar mal pode causar `NullReferenceException` em runtime!

```csharp
string? nome = ObterNome();  // Pode ser null

// O compilador avisa que 'nome' pode ser null
int tamanho = nome.Length;  // ⚠️ Aviso!

// Com ! dizes "eu garanto que não é null"
int tamanho = nome!.Length;  // Sem aviso, mas perigoso se for null!
```

> ⚠️ **Aviso:** Só usa este operador quando tens a **certeza absoluta** que o valor não é null!

### 4. Operador Ternário ? :

- Este operador retorna um de dois valores consoante o valor de uma dada expressão.
    
    ```csharp
    string classificação = (idade >= 18) ? “Adulto” : “Menor”;
    ```
    
- É como se fosse if else. Neste caso, se a idade for igual ou maior a 18, o valor retornado é Adulo, senão é Menor.

O C# permite sobrecarga de operadores. Alterando o seu significado quando aplicados.

## Coleções

1. ***Non-generic collections***: Usadas para trabalhar com `System.Object` e são containers **fracamente tipadas**, resultando em código pouco seguro.
2. **Generic collections**: São mais seguras que as anteriores, pois já são **fortemente tipadas**. Não fazem uso de boxing/unboxing.

### O que significa Fracamente vs Fortemente Tipadas?

#### **Fracamente Tipadas** (Non-generic)
Guardam **qualquer tipo de objeto** como `object`. O compilador não sabe o que está lá dentro!

```csharp
// ArrayList - coleção fracamente tipada (ANTIGA)
ArrayList lista = new ArrayList();
lista.Add(10);           // int
lista.Add("Olá");        // string
lista.Add(3.14);         // double

// 😰 Problema: ao tirar, não sabes o tipo!
int numero = (int)lista[0];  // Precisas de CAST manual
// Se te enganares no cast → ERRO em runtime!
```

#### **Fortemente Tipadas** (Generic)
Só aceitam **um tipo específico** que defines com `<T>`. O compilador protege-te!

```csharp
// List<int> - coleção fortemente tipada (MODERNA) ✅
List<int> numeros = new List<int>();
numeros.Add(10);        // ✅ OK
numeros.Add(20);        // ✅ OK
numeros.Add("Olá");     // ❌ ERRO DE COMPILAÇÃO! Não deixa!

int numero = numeros[0];  // Sem cast necessário!
```


> 💡 Todas as classes de coleções implementam a interface `IEnumerable`, que permite usar `foreach`.

### Tipos Comuns de Coleções Genéricas

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `List<T>` | Lista dinâmica (como um array que cresce) | `List<string> nomes` |
| `Dictionary<K,V>` | Pares chave-valor | `Dictionary<int, string>` |
| `Queue<T>` | Fila (FIFO - First In, First Out) | Fila de atendimento |
| `Stack<T>` | Pilha (LIFO - Last In, First Out) | Ctrl+Z (desfazer) |
| `HashSet<T>` | Conjunto sem duplicados | Lista de emails únicos |

### Inicialização de Coleções

⚠️ **Atenção - Tipos Referência vs Valor:**

**❌ ERRADO - Isto NÃO cria uma cópia:**
```csharp
var a = new List<int> { 1, 2 };
var b = a;  // b aponta para a MESMA lista que a!
b.Add(3);
Console.WriteLine(a.Count);  // Output: 3
Console.WriteLine(b.Count);  // Output: 3
```

> ⚠️ Ambos outputs dão **3** porque `b` não é uma nova lista - é apenas outra referência para a **mesma** lista na memória! Listas são **tipos referência**.

**✅ CORRETO - Para copiar, usa o construtor:**
```csharp
var a = new List<int> { 1, 2 };
var b = new List<int>(a);  // Cria uma NOVA lista com os elementos de 'a'
b.Add(3);
Console.WriteLine(a.Count);  // Output: 2
Console.WriteLine(b.Count);  // Output: 3
```

> ✅ Agora `b` é uma lista **independente**! Alterações em `b` não afetam `a`.

## Delegates

Um **delegate** é como um "ponteiro seguro para métodos". Permite:
- Guardar uma referência a um método numa variável
- Passar métodos como argumentos para outros métodos
- É a base dos **eventos** em C#

### Declaração e Uso Básico

```csharp
// 1. Declarar o tipo delegate (define a "assinatura" do método)
public delegate void MostraMensagem(string msg);

// 2. Criar um método que corresponde à assinatura
public static void Escrever(string msg)
{
    Console.WriteLine(msg);
}

// 3. Usar o delegate
MostraMensagem mostrar = Escrever;  // Associar ao método
mostrar("Olá!");  // Chamar através do delegate
```

> 💡 Pensa num delegate como um "contrato" - qualquer método que cumpra o contrato (mesmos parâmetros e retorno) pode ser usado.

### Métodos Anónimos

Permitir escrever métodos inline no código sem declara um método formal com nome.

Sem nome, sem modificador de acesso, não retorna valor.

### Tipos de delegates (Func, Action, Predicate):

1. **Func**: Tipo genérico de delegate, Tem 0 ou mais parâmetros de entrada e um parâmetro de saída. O último parâmetro é considerado o parâmetro de saída.
    
    ```csharp
    	int Soma(int x, int y){
    		return x+y;
    	}
    	
    	
    	Func<int, int, int> soma = Soma;
    	int resultado = soma(10, 10);
    ```
    
2. **Action**: Do mesmo tipo que Func, mas não devolve resultado. Por exemplo:
    
    ```csharp
    static void ImprimeConsola(int i){
    	Console.WriteLine(i);
    }
    
    static void Main(string[] args){
    	Action imp = ImprimeConsola;
    	imp(10);
    	imp(20);
    	imp(30);
    }

3. **Predicate**: Usado para realizar verificações ou condições lógicas. Retorna um bool. Deve ter um parâmetro de entrada.
    
    ```csharp
    static void Main(string[] args)
    {
    	Predicate estaMai = delegate (string s) {
    		return s.Equals(s.ToUpper());
    	};
    	bool result = estaMai("programacao");
    	Console.WriteLine(result);
    	result = estaMai("WEB");
    	Console.WriteLine(result); }
    
    ```
    
    Este exemplo tem um predicate que usa um delegate anónimo.    ```

## Expressões Lambda

As **expressões lambda** são uma forma **mais curta e elegante** de escrever métodos anónimos.

- Introduzidas no **C# 3.0**
- Usam o operador `=>` (lê-se "vai para" ou "resulta em")
- São a forma preferida de escrever delegates curtos

### Sintaxe

```
(parâmetros) => expressão_ou_bloco
```

### Exemplos Práticos

**Lambda de uma linha (expression body):**
```csharp
// Função que calcula o quadrado
Func<int, int> quadrado = numero => numero * numero;
int resultado = quadrado(5);  // resultado = 25

// Função que soma dois números
Func<int, int, int> soma = (a, b) => a + b;
int total = soma(3, 4);  // total = 7
```

**Lambda com bloco de código:**
```csharp
// Quando precisas de mais de uma linha
Func<int, int> fatorial = n =>
{
    int resultado = 1;
    for (int i = 1; i <= n; i++)
    {
        resultado *= i;
    }
    return resultado;
};

int fat5 = fatorial(5);  // fat5 = 120
```

**Métodos com expression body (C# 6+):**
```csharp
// Em vez de:
public int Quadrado(int numero)
{
    return numero * numero;
}

// Podes escrever:
public int Quadrado(int numero) => numero * numero;

// Também funciona com propriedades!
public string NomeCompleto => $"{PrimeiroNome} {UltimoNome}";
```

### Lambda com LINQ (muito comum!)

```csharp
List<int> numeros = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8 };

// Filtrar números pares
var pares = numeros.Where(n => n % 2 == 0);  // [2, 4, 6, 8]

// Dobrar cada número
var dobrados = numeros.Select(n => n * 2);  // [2, 4, 6, 8, 10, 12, 14, 16]

// Encontrar o primeiro maior que 5
var primeiro = numeros.First(n => n > 5);  // 6
```

### Comparação: Método Normal vs Lambda

```csharp
// 1. Método normal (mais longo)
bool EhPar(int numero)
{
    return numero % 2 == 0;
}
Predicate<int> verificador1 = EhPar;

// 2. Delegate anónimo (médio)
Predicate<int> verificador2 = delegate(int numero)
{
    return numero % 2 == 0;
};

// 3. Lambda (mais curto e limpo!) ✨
Predicate<int> verificador3 = numero => numero % 2 == 0;
```
