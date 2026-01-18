**Powerpoint1**
## C-Sharp
- O objetivo do C# era criar uma linguagem orientada a objetos que pudesse competir com o Java, com uma estrutura robusta para criação de aplicações para Windows. É uma linguagem **strongly typed** (fortemente tipada). Foi desenvolvida por **Anders Hejlsberg** na Microsoft em 2000.
- É uma linguagem muito robusta, com grande suporte para bibliotecas e claro, a integração com o ecossistema .NET.
- Segue o paradigma Orientada a Objetos, promove reutilização de código, através de conceitos como classes, polimorfismo, herança... Levando a um código mais limpo, sustentável e escalável. Também suporta orientação a componentes, facilitando a criação de código reutilizável.
- Suporta programação assíncrona através de `async await`, melhorando o desempenho/resposta da aplicação.
- Integra-se muito bem com outras aplicações da Microsoft, como Azure, SQL Server e Visual Studio.
- Linguagem segura devido a funcionalidades como: forte verificação de tipos, garbage collector e tratamento de exceções.

## Conceitos Programação

1. Namespaces
- Organiza um conjunto de classes entre si. Permite ter classes, métodos e interfaces com o mesmo nome desde que estejam em namespaces diferentes.
- Evita conflitos de nomes (*name collisions*) e melhora a organização do código em projetos grandes.

2. Assemblies (O que é um assembly)
- Pensa num **Assembly** como uma **"caixa"** que contém todo o código compilado da tua aplicação (ou parte dela).
- Quando compilas um projeto C#, o resultado é um Assembly: se for uma **aplicação** gera um `.exe`, se for uma **biblioteca** gera um `.dll`.
    ```
    Código C# (.cs) → Compilador → Assembly (.exe ou .dll)
    ```
- **O que contém um Assembly:**
    | Componente | O que é |
    |------------|---------|
    | **Manifesto** | "Bilhete de identidade" - nome, versão, dependências |
    | **Código MSIL** | O código compilado (ainda não é código máquina) |
    | **Metadados** | Info sobre as classes, métodos, tipos que existem |
    | **Recursos** | Imagens, ficheiros de configuração, etc. |
- **Exemplo:** Quando usas `using System.Text.Json;`, estás a usar classes de um Assembly chamado `System.Text.Json.dll`.
- **Private Assemblies** -> Utilizado por uma única aplicação e armazenado na diretoria da aplicação.
- **Shared Assembly** -> Utilizado normalmente por várias aplicações e é guardado no Global Assembly Cache **(GAC)**.
- **Strong Naming** -> Consiste no nome do assembly, número de versão, informação da cultura, chave pública e assinatura digital. Serve para garantir a integridade e exclusividade de um assembly.

3. GAC (Global Assembly Cache)
- Pensa no GAC como uma **"biblioteca central"** do computador onde ficam DLLs que várias aplicações podem usar ao mesmo tempo.
- **Problema que resolve:** Se tens 10 apps que usam a mesma DLL, em vez de teres 10 cópias (uma em cada pasta), tens **1 única cópia no GAC** que todas partilham.
    ```
    Sem GAC:                        Com GAC:
    App1/Biblioteca.dll             GAC/Biblioteca.dll ← 1 cópia
    App2/Biblioteca.dll                 ↑   ↑   ↑
    App3/Biblioteca.dll             App1  App2  App3
    (cópias duplicadas!)            (todas usam a mesma)
    ```
- **"Acessível por toda a máquina"** = qualquer aplicação no PC pode usar os assemblies do GAC.
- Permite o controlo de versões e a execução lado a lado (*side-by-side*) de diferentes versões de um assembly.
- Localizado em `C:\Windows\Microsoft.NET\assembly`.

4. CTS (Common Type System)
- Define como os tipos de dados são utilizados e geridos no CLR e garante que objetos escritos em linguagens .NET diferentes (C#, F#, VB.NET) interajam entre si.
- **Tipos de dados definidos pelo CTS:**
    | | **Value Types** | **Reference Types** |
    |--|-----------------|---------------------|
    | **Onde ficam** | Stack (memória rápida) | Heap (memória maior) |
    | **O que guardam** | O valor diretamente | Um "ponteiro" para o valor |
    | **Exemplos** | `int`, `double`, `bool`, `struct` | `string`, `class`, `array`, `object` |
    | **Ao copiar** | Cria cópia independente | Copia só a referência |
- **Porque é importante:** O CTS traduz os tipos de cada linguagem para um tipo comum:
    ```
    C# int         →  System.Int32
    F# int         →  System.Int32
    VB.NET Integer →  System.Int32
    ```
    Assim, todas as linguagens "falam a mesma língua" e uma classe feita em C# pode ser usada em F# ou VB.NET sem problemas.


5. CLI (Common Language Infrastructure)
- É uma **especificação/standard** (ECMA-335) que permite que múltiplas linguagens de alto nível sejam utilizadas em diferentes plataformas de computador, sem a necessidade de reescrever para arquiteturas específicas.
- A estrutura .NET é uma **implementação** do CLI. Por exemplo, .NET permite C#, F# e Visual Basic. Com o CLI, é possível utilizar as linguagens sem a necessidade de reescrita da aplicação.

6. CLR (Common Language Runtime)
- Motor de execução (runtime) para aplicações .NET. **Não é o compilador!**
- Fornece serviços como gestão de memória, gestão de threads, tratamento de exceções, segurança, **compilação JIT**, **verificação de código** e **carregamento de assemblies**.
- Permite a interoperabilidade das linguagens e garante que a execução do código é otimizada.

7. Roslyn (.NET Compiler Platform)
- **Compilador oficial** de C# (e VB.NET) - transforma código C# em MSIL (bytecode).
- Comando: `csc.exe` (C# Compiler). Quando fazes `dotnet build`, o Roslyn é usado internamente.
- **Processo completo de compilação:**
    ```
    Código C# (.cs)
          ↓
      [ROSLYN] ← Compilador (C# → MSIL)
          ↓
     MSIL (bytecode) guardado no Assembly (.exe/.dll)
          ↓
       [CLR] ← Runtime (executa a aplicação)
          ↓
        [JIT] ← Compila MSIL → código máquina
          ↓
     Código Nativo (executa no CPU)
    ```

8. GC (Garbage Collector)
- Funcionalidade de gestão de memória automática do CLR.
- Ajuda a libertar a memória ocupada por objetos que já não estão a ser utilizados pela aplicação, evitando desperdício de memória e melhorando o desempenho da aplicação.
- Usa **3 gerações** (0, 1, 2) para otimizar a recolha. Objetos novos estão na geração 0, e objetos que sobrevivem a recolhas passam para gerações superiores.


9. BCL (Base Class Library)
    - Conjunto básico de classes, interfaces e tipos incluídos no framework .NET. Fornece funcionalidade e tipos fundamentais que são necessários para a maioria das aplicações. Por exemplo, tipos de dados, coleções, threading. A BCL é uma parte do Framework Class Library (FCL)


10. FCL (Framework Class Library)
    - Coleção abrangente de classes, tipos de dados e funcionalidades. Inclui tudo da BCL, além de bibliotecas, interação com base de dados.


11. MSIL ou CIL (Microsoft Intermediate Language ou Common Intermediate Language)
- **MSIL NÃO é linguagem máquina!** É um código **intermédio** (bytecode) que ainda precisa de ser convertido.
- **Diferença entre MSIL e Código Nativo:**
    | | **MSIL/CIL (Bytecode)** | **Código Nativo (Linguagem Máquina)** |
    |--|-------------------------|---------------------------------------|
    | **O que é** | Código **intermédio** | Código que o **CPU executa diretamente** |
    | **Quem entende** | O CLR/.NET | O processador (Intel, AMD, ARM...) |
    | **Independente da CPU?** | ✅ Sim | ❌ Não (específico para cada CPU) |
    | **Quando é criado** | Ao compilar (Roslyn) | Ao executar (JIT) |
- **Analogia:** MSIL é como **Esperanto** (língua universal) - todos os tradutores entendem, mas depois é traduzido para a **língua local** (código nativo do CPU).
- **Exemplo prático:**
    ```
    MSIL: "adicionar dois números"     ← Instrução genérica
             ↓ [JIT]
    Código Nativo Intel: ADD EAX, EBX  ← Instrução para CPU Intel
    Código Nativo ARM:   ADD R0, R1    ← Instrução para CPU ARM
    ```


12. PE (Portable Executable)
- PE é o **formato/estrutura padrão** que o Windows usa para organizar ficheiros executáveis (.exe, .dll).
- Pensa num ficheiro PE como um **contentor padronizado** - não importa o que está dentro, todos têm a mesma estrutura exterior.
- **O que define:** onde começa o código, onde estão os dados, que bibliotecas precisa, como carregar na memória.
- **Estrutura simplificada:**
    ```
    ┌─────────────────────────────┐
    │  Cabeçalho DOS/PE           │ ← Info: 32/64-bit, tipo de CPU
    ├─────────────────────────────┤
    │  Secções:                   │
    │    .text   → Código (MSIL)  │
    │    .data   → Dados/Variáveis│
    │    .rsrc   → Recursos       │ ← Ícones, imagens
    └─────────────────────────────┘
    ```
- **Ficheiros que usam formato PE:** `.exe` (aplicações), `.dll` (bibliotecas), `.sys` (drivers)
- **Resumindo:** PE é como o formato `.docx` para Word - define como a informação está organizada para o Windows conseguir ler e executar.


13. JIT (Just-In-Time Compilation)
- Processo de conversão do código MSIL/CIL em código de máquina nativo **no momento da execução**.
- **JIT Clássico:**
    ```
    App inicia → Encontra método → Compila para código nativo → Executa
                                        (demora um pouco)
    ```
- **Tiered Compilation** (padrão atual no .NET):
    ```
    Tier 0: Compila RÁPIDO (pouca otimização) → Executa logo
                ↓ (se o método for usado muitas vezes)
    Tier 1: Recompila com OTIMIZAÇÃO total → Substitui o anterior
    ```
    | Tier | Velocidade compilação | Qualidade código |
    |------|----------------------|------------------|
    | **Tier 0** | ⚡ Muito rápida | 😐 Básico |
    | **Tier 1** | 🐢 Mais lenta | 🚀 Otimizado |
    
    **Vantagem:** App arranca rápido (Tier 0) e depois fica otimizada (Tier 1).

- **AOT (Ahead-of-Time)** - Compila **ANTES** de executar:
    ```
    Ao publicar: C# → MSIL → Código Nativo (já pronto!)
    Ao executar: Executa diretamente (sem JIT!)
    ```
    | | **JIT** | **AOT** |
    |--|---------|---------|
    | **Quando compila** | Ao executar | Ao publicar |
    | **Arranque da app** | 🐢 Mais lento | ⚡ Instantâneo |
    | **Tamanho ficheiro** | Menor | Maior |
    | **Portabilidade** | ✅ Qualquer CPU | ❌ Específico |
    | **Usado em** | Apps normais | iOS, jogos, microserviços |

- **Resumindo:**
    - **JIT** = compila na hora de executar
    - **Tiered** = compila rápido primeiro, otimiza depois ✅
    - **AOT** = compila tudo antes, executa instantaneamente
14. Boxing
    - Processo de conversão de um tipo de valor num tipo de objeto
        
        ```
        int i = 10;
        Object o = i
        ```
        
15. Unboxing
- Processo inverso ao Boxing. Desta vez usa-se um cast para dizer qual o tipo de dados que queremos.
        
    ```csharp
    Object o = 10;
    int i = (int)o; // Unboxing
    ```
16. Managed VS Unmanaged Code
- **Managed Code** : executado sob controlo do CLR, proporcionando funcionalidades automáticas como gestão de memória.
- **Unmanaged Code** : executado diretamente no SO, exige gestão explícita da memória. Pode ser acedido via **P/Invoke** - chamar funções de DLLs do Windows (C/C++) ou **COM Interop** - usar componentes COM antigos (Office, ActiveX).


17. Passagem de parâmetros (ref vs valor)
- Se passarmos uma variável por valor (método normal) para uma função e alterarmos lá dentro o valor, fora da função o valor permanece inalterado.
- Se passarmos por referência (através da keyword `ref`) o valor da variável altera num escopo global.
- **Nota:** Reference Types (classes) já passam a referência por defeito; Value Types (structs, int, etc.) passam uma cópia.
- **Exemplo:**
    ```csharp
    static void SemRef(int numero) { numero = 100; }
    static void ComRef(ref int numero) { numero = 100; }

    static void Main()
    {
        int valor = 10;
        
        SemRef(valor);
        Console.WriteLine(valor);  // Output: 10 (não mudou!)
        
        ComRef(ref valor);
        Console.WriteLine(valor);  // Output: 100 (mudou!)
    }
    ```

18. Out Keyword
- A **`out` keyword** em C# é usada para passar argumentos para métodos **por referência**, permitindo que o método modifique o valor da variável e retorne essa modificação ao chamador.
- **Diferença entre `ref` e `out`:**
    | | **ref** | **out** |
    |--|---------|---------|
    | **Antes de chamar** | Variável **deve estar inicializada** | **Não precisa** estar inicializada |
    | **Dentro do método** | Pode usar ou não | **Obrigatório atribuir** valor |
    | **Uso típico** | Modificar valor existente | Retornar múltiplos valores |
- **Exemplo:**
    ```csharp
    // ref - variável TEM de ter valor antes
    static void ComRef(ref int x) { x = x + 10; }
    int a = 5;           // ← Obrigatório inicializar!
    ComRef(ref a);       // a = 15

    // out - variável NÃO precisa ter valor antes
    static void ComOut(out int x) { x = 100; }  // ← Obrigatório atribuir!
    int b;               // ← Não precisa inicializar
    ComOut(out b);       // b = 100
    ```

19. *as* & *is* keywords
- `as` → tenta converter um objeto para outro tipo e retorna `null` se falhar. Só funciona com reference types (classes), não com int, double, etc.
- `is` → verifica se um objeto é de um dado tipo de dados. Devolve `false` caso não seja.
- **Diferença entre `as` e cast direto:**
    | | **as** | **Cast direto** |
    |--|--------|-----------------|
    | **Se falhar** | Retorna `null` | Lança `InvalidCastException` |
    | **Uso típico** | Quando não tens certeza do tipo | Quando tens certeza |
    | **Funciona com** | Só reference types | Qualquer tipo |

- **Exemplos:**
    ```csharp
    // Exemplo com classes
    class Pessoa { public string Nome { get; set; } }
    class Cliente : Pessoa { public int NumeroCliente { get; set; } }
    
    // Criar objetos
    Pessoa xia = new Cliente { Nome = "Xia", NumeroCliente = 123 };
    Pessoa maria = new Pessoa { Nome = "Maria" };
    
    // ═══════════════════════════════════════════════════════════
    // AS - Conversão segura (retorna null se falhar)
    // ═══════════════════════════════════════════════════════════
    Cliente c1 = xia as Cliente;    // ✅ Funciona! c1 = Cliente com "Xia"
    Cliente c2 = maria as Cliente;  // ❌ Falha! c2 = null (maria não é Cliente)
    
    // Uso típico com verificação de null
    if (c1 != null)
    {
        Console.WriteLine(c1.NumeroCliente);  // 123
    }
    
    // ═══════════════════════════════════════════════════════════
    // IS - Verificação de tipo (retorna bool)
    // ═══════════════════════════════════════════════════════════
    bool resultado1 = xia is Cliente;    // true (xia é Cliente)
    bool resultado2 = maria is Cliente;  // false (maria não é Cliente)
    
    // ═══════════════════════════════════════════════════════════
    // IS com Pattern Matching (C# 7+) - Verifica E converte!
    // ═══════════════════════════════════════════════════════════
    if (xia is Cliente cliente)  // Verifica e já cria variável "cliente"
    {
        Console.WriteLine(cliente.NumeroCliente);  // 123
    }
    
    // ═══════════════════════════════════════════════════════════
    // Cast direto - Lança exceção se falhar!
    // ═══════════════════════════════════════════════════════════
    Cliente c3 = (Cliente)xia;    // ✅ Funciona!
    Cliente c4 = (Cliente)maria;  // 💥 ERRO! InvalidCastException
    ```

- **Quando usar cada um:**
    | Situação | Usar |
    |----------|------|
    | Não tens certeza se a conversão vai funcionar | `as` + verificar null |
    | Queres verificar tipo E converter numa linha | `is` com pattern matching |
    | Tens **certeza absoluta** que a conversão funciona | Cast direto `(Tipo)` |
    | Só queres verificar o tipo, sem converter | `is` |


