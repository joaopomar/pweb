**Powerpoint4**

---

## Entity Framework (EF)

### O que é?

O **Entity Framework (EF)** é um **ORM (Object Relational Mapping)**, ou seja, um "mapeador objeto-relacional".

**Mas o que significa isto na prática?**

Imagina que tens uma base de dados com tabelas (como uma tabela de `Clientes` ou `Produtos`). Normalmente, para interagir com essas tabelas, terias de escrever comandos SQL manualmente, como:

```sql
SELECT * FROM Clientes WHERE Id = 1;
INSERT INTO Clientes (Nome, Email) VALUES ('Maria', 'maria@email.com');
```

Com o Entity Framework, **não precisas de escrever SQL**! Em vez disso, trabalhas com **classes C#** que representam as tabelas. O EF traduz automaticamente as tuas operações em C# para comandos SQL.

### Para que serve?

- **Elimina a necessidade de escrever SQL** manualmente na maioria dos casos
- **Abstrai a ligação com a base de dados** – não precisas de te preocupar com os detalhes técnicos da conexão
- **Facilita as operações CRUD** (Create, Read, Update, Delete) na base de dados
- **Aumenta a produtividade** – escreves menos código e com menos erros

---

### Conceitos Fundamentais do Entity Framework

#### 1. Classes de Domínio (Entidades)

As **classes de domínio** (ou **entidades**) são classes C# normais que representam as tabelas da base de dados. Cada propriedade da classe representa uma coluna da tabela.

```csharp
// Esta classe representa a tabela "Produtos" na base de dados
public class Produto
{
    public int Id { get; set; }           // Coluna Id (chave primária)
    public string Nome { get; set; }       // Coluna Nome
    public decimal Preco { get; set; }     // Coluna Preco
    public int Stock { get; set; }         // Coluna Stock
}
```

**Regras importantes:**
- Por convenção, uma propriedade chamada `Id` ou `NomeDaClasseId` é automaticamente a **chave primária**
- O nome da tabela será o **plural** do nome da classe (Produto → Produtos)
- Cada instância da classe = uma linha na tabela

```
Classe Produto          →    Tabela Produtos
─────────────────────        ─────────────────────────────────────
Id: int                      | Id | Nome      | Preco  | Stock |
Nome: string                 |----|-----------|--------|-------|
Preco: decimal               | 1  | Caderno   | 2.50   | 100   |
Stock: int                   | 2  | Caneta    | 0.80   | 500   |
                             | 3  | Borracha  | 0.30   | 200   |
```

---

#### 2. DbContext - O Coração do Entity Framework ❤️

O **DbContext** é a classe mais importante do Entity Framework. Funciona como uma **"ponte"** entre o teu código C# e a base de dados.

**Analogia:**
Imagina que o DbContext é como um **funcionário de balcão** num armazém. Tu dizes-lhe o que queres (produtos, clientes, etc.) e ele vai buscar ou guardar na base de dados por ti.

```csharp
public class AppDbContext : DbContext
{
    // Construtor - recebe as opções de configuração
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
    }
    
    // DbSets - cada um representa uma tabela
    public DbSet<Produto> Produtos { get; set; }
    public DbSet<Cliente> Clientes { get; set; }
    public DbSet<Categoria> Categorias { get; set; }
}
```

**O que o DbContext faz:**
| Função | Descrição |
|--------|-----------|
| **Gestão de conexão** | Abre e fecha a conexão com a BD automaticamente |
| **Queries** | Permite fazer consultas à BD usando LINQ |
| **Tracking** | Rastreia alterações feitas às entidades |
| **Persistência** | Guarda alterações na BD com `SaveChanges()` |
| **Cache** | Mantém entidades em memória para melhor performance |

---

#### 3. DbSet<T> - Representa uma Tabela

O **DbSet<T>** representa uma **tabela** na base de dados. Através dele fazes todas as operações de consulta e modificação.

```csharp
public DbSet<Produto> Produtos { get; set; }  // Tabela Produtos
public DbSet<Cliente> Clientes { get; set; }  // Tabela Clientes
```

**O que podes fazer com um DbSet:**

```csharp
// CONSULTAR dados
var produtos = _context.Produtos.ToList();           // Todos os produtos
var produto = _context.Produtos.Find(1);             // Produto com Id = 1
var caros = _context.Produtos.Where(p => p.Preco > 100);  // Filtrar

// ADICIONAR dados
_context.Produtos.Add(novoProduto);                  // Adicionar um
_context.Produtos.AddRange(listaProdutos);           // Adicionar vários

// REMOVER dados
_context.Produtos.Remove(produto);                   // Remover um
_context.Produtos.RemoveRange(listaProdutos);        // Remover vários

// ATUALIZAR dados
_context.Produtos.Update(produto);                   // Atualizar um
```

---

#### 4. SaveChanges() - Guardar Alterações 💾

**MUITO IMPORTANTE:** As operações `Add`, `Remove`, `Update` **NÃO** guardam imediatamente na base de dados! Apenas marcam as entidades para serem alteradas.

Para **efetivamente guardar** na base de dados, tens de chamar `SaveChanges()`.

```csharp
// 1. Marca o produto para ser adicionado (ainda NÃO está na BD!)
_context.Produtos.Add(novoProduto);

// 2. AGORA sim, guarda na base de dados!
_context.SaveChanges();
```

**Analogia:**
É como um carrinho de compras online:
1. Adicionas produtos ao carrinho (`Add`) - ainda não compraste nada
2. Finalizas a compra (`SaveChanges()`) - agora sim, a encomenda é feita

**Exemplo completo:**
```csharp
// Adicionar 3 produtos (ainda não estão na BD)
_context.Produtos.Add(produto1);
_context.Produtos.Add(produto2);
_context.Produtos.Add(produto3);

// Modificar um cliente (ainda não está guardado)
cliente.Nome = "Novo Nome";

// Remover uma categoria (ainda não foi removida)
_context.Categorias.Remove(categoria);

// AGORA todas as alterações são guardadas de uma vez!
_context.SaveChanges();
// → INSERT produto1, INSERT produto2, INSERT produto3
// → UPDATE cliente
// → DELETE categoria
```

---

#### 5. Estados das Entidades (Entity States) 🚦

O Entity Framework **rastreia** o estado de cada entidade para saber o que fazer quando chamares `SaveChanges()`.

| Estado | Significado | O que acontece no SaveChanges() |
|--------|-------------|--------------------------------|
| **Added** | Entidade nova, não existe na BD | Executa `INSERT` |
| **Modified** | Entidade foi alterada | Executa `UPDATE` |
| **Deleted** | Entidade marcada para remoção | Executa `DELETE` |
| **Unchanged** | Entidade não foi alterada | Nada acontece |
| **Detached** | Entidade não está a ser rastreada | Nada acontece |

**Como verificar o estado:**
```csharp
var estado = _context.Entry(produto).State;
Console.WriteLine(estado);  // Added, Modified, Deleted, etc.
```

**Exemplo visual do fluxo:**
```
Produto novo = new Produto()     →  Estado: Detached (não rastreado)
         ↓
_context.Produtos.Add(novo)      →  Estado: Added
         ↓
_context.SaveChanges()           →  INSERT na BD → Estado: Unchanged
         ↓
produto.Preco = 99.99            →  Estado: Modified
         ↓
_context.SaveChanges()           →  UPDATE na BD → Estado: Unchanged
         ↓
_context.Produtos.Remove(prod)   →  Estado: Deleted
         ↓
_context.SaveChanges()           →  DELETE na BD → Entidade removida
```

---

#### 6. Operações CRUD Completas

**CRUD** = **C**reate, **R**ead, **U**pdate, **D**elete

##### CREATE (Criar/Inserir)

```csharp
// Criar um novo produto
var novoProduto = new Produto
{
    Nome = "Caderno A4",
    Preco = 3.50m,
    Stock = 100
};

// Adicionar ao contexto
_context.Produtos.Add(novoProduto);

// Guardar na base de dados
_context.SaveChanges();

// Após SaveChanges, o Id é preenchido automaticamente!
Console.WriteLine(novoProduto.Id);  // Ex: 1
```

##### READ (Ler/Consultar)

```csharp
// Buscar TODOS os produtos
List<Produto> todos = _context.Produtos.ToList();

// Buscar por ID (chave primária) - método mais eficiente!
Produto produto = _context.Produtos.Find(5);

// Buscar por ID com LINQ
Produto produto = _context.Produtos.FirstOrDefault(p => p.Id == 5);

// Buscar com condição
List<Produto> baratos = _context.Produtos
    .Where(p => p.Preco < 10)
    .ToList();

// Buscar com várias condições
List<Produto> resultado = _context.Produtos
    .Where(p => p.Preco < 50 && p.Stock > 0)
    .OrderBy(p => p.Nome)
    .ToList();
```

##### UPDATE (Atualizar)

```csharp
// Método 1: Buscar, modificar e guardar
var produto = _context.Produtos.Find(1);  // Busca o produto
produto.Preco = 5.99m;                     // Modifica (estado → Modified)
produto.Stock = 150;
_context.SaveChanges();                    // Guarda (executa UPDATE)

// Método 2: Atualizar entidade completa (quando vem de fora)
var produtoEditado = new Produto { Id = 1, Nome = "Novo", Preco = 9.99m };
_context.Produtos.Update(produtoEditado);  // Marca como Modified
_context.SaveChanges();
```

##### DELETE (Remover)

```csharp
// Método 1: Buscar e remover
var produto = _context.Produtos.Find(1);
_context.Produtos.Remove(produto);
_context.SaveChanges();

// Método 2: Remover sem buscar (mais eficiente)
var produto = new Produto { Id = 1 };       // Só precisa do Id
_context.Produtos.Remove(produto);
_context.SaveChanges();

// Remover vários de uma vez
var produtosSemStock = _context.Produtos.Where(p => p.Stock == 0);
_context.Produtos.RemoveRange(produtosSemStock);
_context.SaveChanges();
```

---

#### 7. Tracking vs No-Tracking 👁️

O EF **rastreia** (tracking) todas as entidades que consultas. Isto permite detetar alterações automaticamente, mas consome memória.

##### Com Tracking (padrão)
```csharp
// Entidade É rastreada - alterações são detetadas
var produto = _context.Produtos.Find(1);
produto.Preco = 99.99m;    // EF deteta esta alteração!
_context.SaveChanges();     // UPDATE é executado
```

##### Sem Tracking (AsNoTracking)
```csharp
// Entidade NÃO é rastreada - apenas leitura, mais rápido
var produto = _context.Produtos
    .AsNoTracking()
    .FirstOrDefault(p => p.Id == 1);

produto.Preco = 99.99m;    // EF NÃO deteta!
_context.SaveChanges();     // Nada acontece!
```

**Quando usar cada um:**
| Situação | Usar |
|----------|------|
| Vais **modificar** os dados | Tracking (padrão) |
| Apenas **leitura** (ex: mostrar numa página) | `AsNoTracking()` - mais rápido |
| Consultas **grandes** (muitos registos) | `AsNoTracking()` - menos memória |

---

#### 8. Relações entre Tabelas 🔗

No mundo real, as tabelas relacionam-se entre si. O EF suporta todos os tipos de relações.

##### Relação Um-para-Muitos (1:N) - A mais comum!

Um **Categoria** tem muitos **Produtos**. Um **Produto** pertence a uma **Categoria**.

```csharp
public class Categoria
{
    public int Id { get; set; }
    public string Nome { get; set; }
    
    // Propriedade de navegação - UMA categoria tem MUITOS produtos
    public List<Produto> Produtos { get; set; }
}

public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; }
    public decimal Preco { get; set; }
    
    // Chave estrangeira - cada produto pertence a UMA categoria
    public int CategoriaId { get; set; }
    
    // Propriedade de navegação - acesso à categoria do produto
    public Categoria Categoria { get; set; }
}
```

**Visualização:**
```
Tabela Categorias              Tabela Produtos
─────────────────              ────────────────────────────────────
| Id | Nome       |            | Id | Nome     | Preco | CategoriaId |
|----|------------|            |----|----------|-------|-------------|
| 1  | Papelaria  |  ←─────┐   | 1  | Caderno  | 2.50  | 1           |
| 2  | Eletrónicos|        ├── | 2  | Caneta   | 0.80  | 1           |
                           └── | 3  | Borracha | 0.30  | 1           |
                               | 4  | Rato USB | 15.00 | 2           |
```

##### Relação Um-para-Um (1:1)

Um **User** tem um **UserProfile**. Um **UserProfile** pertence a um **User**.

```csharp
public class User
{
    public int Id { get; set; }
    public string Email { get; set; }
    
    public UserProfile Profile { get; set; }  // UM user tem UM profile
}

public class UserProfile
{
    public int Id { get; set; }
    public string Foto { get; set; }
    public string Bio { get; set; }
    
    public int UserId { get; set; }           // Chave estrangeira
    public User User { get; set; }            // Propriedade de navegação
}
```

##### Relação Muitos-para-Muitos (N:N)

Um **Estudante** pode ter muitas **Disciplinas**. Uma **Disciplina** pode ter muitos **Estudantes**.

```csharp
public class Estudante
{
    public int Id { get; set; }
    public string Nome { get; set; }
    
    public List<Disciplina> Disciplinas { get; set; }
}

public class Disciplina
{
    public int Id { get; set; }
    public string Nome { get; set; }
    
    public List<Estudante> Estudantes { get; set; }
}
```

O EF Core 5+ cria automaticamente uma **tabela de junção** (EstudanteDisciplina).

---

#### 9. Carregar Dados Relacionados (Loading)

Quando tens relações, como carregas os dados relacionados?

##### Eager Loading (Carregamento Antecipado) - `.Include()`

Carrega os dados relacionados **na mesma query**.

```csharp
// Carrega produtos E a sua categoria numa só query
var produtos = _context.Produtos
    .Include(p => p.Categoria)    // Inclui a categoria!
    .ToList();

// Agora podes aceder:
foreach (var p in produtos)
{
    Console.WriteLine($"{p.Nome} - Categoria: {p.Categoria.Nome}");
}

// Include aninhado (vários níveis)
var categorias = _context.Categorias
    .Include(c => c.Produtos)           // Inclui produtos
        .ThenInclude(p => p.Fornecedor) // E o fornecedor de cada produto
    .ToList();
```

**SQL gerado:**
```sql
SELECT p.*, c.*
FROM Produtos p
LEFT JOIN Categorias c ON p.CategoriaId = c.Id
```

##### Lazy Loading (Carregamento Preguiçoso)

Carrega dados relacionados **apenas quando acedes** a eles. Precisa de configuração extra.

```csharp
var produto = _context.Produtos.Find(1);

// Neste momento, Categoria ainda NÃO foi carregada

var nomeCategoria = produto.Categoria.Nome;  // AGORA faz query para carregar!
```

⚠️ **Cuidado:** Pode causar muitas queries pequenas (problema N+1).

##### Explicit Loading (Carregamento Explícito)

Tu decides **quando** carregar os dados relacionados.

```csharp
var produto = _context.Produtos.Find(1);

// Carrega a categoria explicitamente
_context.Entry(produto)
    .Reference(p => p.Categoria)
    .Load();

// Agora podes aceder
Console.WriteLine(produto.Categoria.Nome);
```

##### Comparação dos 3 métodos:

| Método | Quando carrega | Vantagem | Desvantagem |
|--------|---------------|----------|-------------|
| **Eager** (.Include) | Na query principal | Uma só query | Pode trazer dados desnecessários |
| **Lazy** | Quando acedes | Automático | Muitas queries (N+1) |
| **Explicit** | Quando pedes | Controlo total | Mais código |

---

### As 3 Abordagens do Entity Framework

O EF oferece três formas diferentes de trabalhar, dependendo da situação:

#### 1. Code First (Código Primeiro) ⭐ *Mais usada atualmente*

**O que é?**
Primeiro escreves as classes C#, e depois o EF **gera automaticamente** a base de dados com base nessas classes.

**Quando usar?**
- Quando estás a começar um projeto novo
- Quando ainda não tens base de dados criada
- Quando preferes ter controlo total sobre o código

**Exemplo do fluxo:**
```
Classes C# → Entity Framework → Base de Dados (criada automaticamente)
```

---

#### 2. Database First (Base de Dados Primeiro)

**O que é?**
Já tens uma base de dados existente, e o EF **gera automaticamente** as classes C# com base nas tabelas que já existem.

**Quando usar?**
- Quando já existe uma base de dados criada (por exemplo, de um sistema antigo)
- Quando a base de dados já tem muitos dados inseridos
- Quando não faz sentido recriar tudo do zero

**Exemplo do fluxo:**
```
Base de Dados existente → Entity Framework → Classes C# (geradas automaticamente)
```

**Nota importante:** Se já tens uma base de dados com dados, usar Code First poderia causar problemas porque terias de recriar as tabelas e poderiam ocorrer erros de migrações.

---

#### 3. Model First (Modelo Primeiro)

**O que é?**
Usas um **designer visual** (uma ferramenta gráfica) para desenhar as entidades e as suas relações. Depois, o EF gera tanto as classes como a base de dados.

**Quando usar?**
- Pouco usado atualmente
- Era mais comum em versões antigas do Entity Framework

**Exemplo do fluxo:**
```
Designer Visual → Entity Framework → Classes C# + Base de Dados
```

---

### Como usar o Entity Framework (Passo a Passo)

Para configurar o Entity Framework numa aplicação, segue estes passos:

#### Passo 1: Instalar os Pacotes NuGet

Primeiro, precisas de instalar os pacotes necessários:

```powershell
# Pacote principal do EF Core
Install-Package Microsoft.EntityFrameworkCore

# Pacote para SQL Server (ou outro provider)
Install-Package Microsoft.EntityFrameworkCore.SqlServer

# Ferramentas para migrações
Install-Package Microsoft.EntityFrameworkCore.Tools
```

#### Passo 2: Criar as Classes de Domínio

Crias as classes que vão representar as tabelas na base de dados.

```csharp
public class Cliente
{
    public int Id { get; set; }
    public string Nome { get; set; }
    public string Email { get; set; }
    
    // Relação: um cliente pode ter muitas encomendas
    public List<Encomenda> Encomendas { get; set; }
}

public class Encomenda
{
    public int Id { get; set; }
    public DateTime Data { get; set; }
    public decimal Total { get; set; }
    
    // Relação: uma encomenda pertence a um cliente
    public int ClienteId { get; set; }
    public Cliente Cliente { get; set; }
}
```

#### Passo 3: Criar o Contexto da Base de Dados

O **DbContext** é a classe especial que funciona como uma "ponte" entre o teu código C# e a base de dados.

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
    }
    
    // Cada DbSet = uma tabela
    public DbSet<Cliente> Clientes { get; set; }
    public DbSet<Encomenda> Encomendas { get; set; }
    
    // Configurações adicionais (opcional)
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Aqui podes usar Fluent API para configurações avançadas
        modelBuilder.Entity<Cliente>()
            .HasMany(c => c.Encomendas)
            .WithOne(e => e.Cliente)
            .HasForeignKey(e => e.ClienteId);
    }
}
```

#### Passo 4: Registar o DbContext no Program.cs

Tens de "registar" o contexto para que a aplicação saiba que ele existe.

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Registar o DbContext com a connection string
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

var app = builder.Build();
```

#### Passo 5: Definir a Connection String no appsettings.json

A **Connection String** é o "endereço" da tua base de dados – diz ao EF onde ela está e como se ligar.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=MinhaApp;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

**Partes da Connection String:**
| Parte | Significado |
|-------|-------------|
| `Server=localhost` | Servidor onde está a BD (localhost = no teu PC) |
| `Database=MinhaApp` | Nome da base de dados |
| `Trusted_Connection=True` | Usa autenticação Windows |
| `TrustServerCertificate=True` | Aceita certificado do servidor |

#### Passo 6: Criar e Aplicar Migrações

```powershell
# Criar a primeira migração
Add-Migration "CriacaoInicial"

# Aplicar a migração (cria a BD e tabelas)
Update-Database
```

#### Passo 7: Usar o DbContext nos Controllers/Services

```csharp
public class ClientesController : Controller
{
    private readonly AppDbContext _context;
    
    // Injeção de dependência - o DbContext é injetado automaticamente
    public ClientesController(AppDbContext context)
    {
        _context = context;
    }
    
    // Listar todos os clientes
    public IActionResult Index()
    {
        var clientes = _context.Clientes.ToList();
        return View(clientes);
    }
    
    // Criar novo cliente
    [HttpPost]
    public IActionResult Criar(Cliente cliente)
    {
        _context.Clientes.Add(cliente);
        _context.SaveChanges();
        return RedirectToAction("Index");
    }
}
```

---

### Fluent API vs Data Annotations

Existem **duas formas** de configurar o modelo EF:

#### Data Annotations (Atributos nas classes)
```csharp
[Table("Produtos")]
public class Produto
{
    [Key]
    public int Id { get; set; }
    
    [Required]
    [MaxLength(100)]
    public string Nome { get; set; }
}
```

#### Fluent API (No método OnModelCreating)
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Produto>(entity =>
    {
        entity.ToTable("Produtos");
        entity.HasKey(p => p.Id);
        entity.Property(p => p.Nome)
            .IsRequired()
            .HasMaxLength(100);
    });
}
```

**Quando usar cada um:**
| Situação | Recomendado |
|----------|-------------|
| Configurações simples | Data Annotations |
| Configurações complexas | Fluent API |
| Manter classes "limpas" | Fluent API |
| Relações complexas | Fluent API |

---

### Resumo do Entity Framework

| Conceito | O que é |
|----------|---------|
| **ORM** | Mapeador entre objetos C# e tabelas BD |
| **DbContext** | "Ponte" entre código e BD |
| **DbSet<T>** | Representa uma tabela |
| **SaveChanges()** | Guarda alterações na BD |
| **Entity States** | Estados das entidades (Added, Modified, etc.) |
| **Include()** | Carregar dados relacionados |
| **AsNoTracking()** | Consultas só de leitura (mais rápidas) |
| **Migrations** | Controlo de versões do esquema BD |
```

---

## Migrações

### O que são Migrações?

As **migrações** são como um "histórico de alterações" da estrutura da tua base de dados. Sempre que alteras as tuas classes de domínio (adicionas uma propriedade, crias uma nova classe, etc.), precisas de atualizar a base de dados para refletir essas mudanças.

**Analogia simples:**
Imagina que a base de dados é uma casa. As migrações são como as plantas/projetos de cada remodelação que fizeste. Se adicionaste um quarto, tens um projeto para isso. Se mudaste a cozinha, tens outro projeto. Assim, consegues ver todo o histórico de alterações.

### Como funciona?

1. **Tu alteras as classes de domínio** (por exemplo, adicionas uma nova propriedade `Telefone` à classe `Cliente`)
2. **Crias uma migração** – o EF compara o estado atual das classes com o estado anterior e gera um ficheiro com as diferenças
3. **Aplicas a migração** – o EF executa os comandos SQL necessários para atualizar a base de dados

### Porque são importantes?

- **Mantêm a base de dados sincronizada** com o código
- **Guardam histórico** de todas as alterações
- **Permitem reverter alterações** se algo correr mal
- **Facilitam o trabalho em equipa** – todos podem aplicar as mesmas migrações

### Como usar as Migrações (Passo a Passo)

Os comandos são executados na **Consola do Gestor de Pacotes NuGet** (Package Manager Console) no Visual Studio.

#### Passo 1: Criar a Primeira Migração

Quando crias as tuas classes de domínio pela primeira vez e ainda não tens base de dados:

```powershell
Add-Migration "NomeDaMigracao"
```

**Exemplo prático:**
```powershell
Add-Migration "CriarTabelaClientes"
```

Este comando cria um ficheiro de migração com:
- Um método `Up()` – o que fazer para aplicar a migração
- Um método `Down()` – o que fazer para reverter a migração

#### Passo 2: Aplicar a Migração à Base de Dados

```powershell
Update-Database
```

Este comando:
- Lê a migração criada
- Gera os comandos SQL necessários
- Executa esses comandos na base de dados
- Cria/altera as tabelas conforme necessário

### Exemplo Completo de Fluxo

```
1. Crias a classe Cliente com Id, Nome, Email
2. Executas: Add-Migration "CriarTabelaClientes"
3. Executas: Update-Database
   → Tabela Clientes é criada na BD

4. Adicionas propriedade Telefone à classe Cliente
5. Executas: Add-Migration "AdicionarTelefoneAoCliente"
6. Executas: Update-Database
   → Coluna Telefone é adicionada à tabela Clientes
```

### Comandos Úteis Adicionais

| Comando | O que faz |
|---------|-----------|
| `Update-Database` | Aplica todas as migrações pendentes |
| `Remove-Migration` | Remove a última migração (se ainda não foi aplicada) |
| `Get-Migration` | Lista todas as migrações |
| `Update-Database -Migration "NomeMigracao"` | Reverte para uma migração específica |

---

## Scaffold (Engenharia Reversa)

### O que é Scaffold?

O **Scaffold** (também chamado de **Reverse Engineering** ou **Engenharia Reversa**) é o processo de **gerar automaticamente** as classes C# (entidades e DbContext) a partir de uma **base de dados já existente**.

**Analogia simples:**
Imagina que tens uma casa já construída (a base de dados) e queres obter as plantas dessa casa (as classes C#). O Scaffold é como um arquiteto que olha para a casa e desenha automaticamente todas as plantas!

### Para que serve?

- **Gerar código automaticamente** a partir de uma BD existente
- **Poupar tempo** – não precisas de criar manualmente todas as classes
- **Garantir correspondência** – as classes geradas refletem exatamente a estrutura da BD
- **Facilitar a migração** – se tens um sistema antigo com BD, podes criar rapidamente o código C#

### Quando usar Scaffold?

| Situação | Usar Scaffold? |
|----------|----------------|
| Já tens uma base de dados com tabelas criadas | ✅ Sim |
| A BD foi criada por outra equipa/sistema | ✅ Sim |
| Estás a começar um projeto do zero | ❌ Não (usa Code First) |
| Queres controlo total sobre as classes | ❌ Não (cria manualmente) |

### Scaffold vs Code First

```
CODE FIRST (Classes → Base de Dados)
────────────────────────────────────
Classes C#  →  Migrações  →  Base de Dados
(tu crias)     (EF gera)     (EF cria)

SCAFFOLD / DATABASE FIRST (Base de Dados → Classes)
───────────────────────────────────────────────────
Base de Dados  →  Scaffold  →  Classes C#
(já existe)       (comando)    (EF gera)
```

---

### Como usar o Scaffold (Passo a Passo)

#### Pré-requisitos

Antes de usar o Scaffold, precisas de ter instalado:

```powershell
# Pacote principal do EF Core
Install-Package Microsoft.EntityFrameworkCore

# Pacote para SQL Server (ou outro provider da tua BD)
Install-Package Microsoft.EntityFrameworkCore.SqlServer

# Ferramentas de design (OBRIGATÓRIO para scaffold)
Install-Package Microsoft.EntityFrameworkCore.Design

# Ferramentas para comandos (se usares Package Manager Console)
Install-Package Microsoft.EntityFrameworkCore.Tools
```

#### Comando Principal: Scaffold-DbContext

O comando para gerar as classes é o **Scaffold-DbContext**:

```powershell
Scaffold-DbContext "Connection String" Microsoft.EntityFrameworkCore.SqlServer
```

**Partes do comando:**
| Parte | Descrição |
|-------|-----------|
| `Scaffold-DbContext` | O comando principal |
| `"Connection String"` | String de ligação à BD |
| `Microsoft.EntityFrameworkCore.SqlServer` | Provider da BD (SQL Server neste caso) |

#### Exemplo Prático Básico

```powershell
Scaffold-DbContext "Server=localhost;Database=MinhaLoja;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer
```

Este comando vai:
1. Ligar-se à base de dados `MinhaLoja`
2. Ler todas as tabelas
3. Gerar uma classe para cada tabela
4. Gerar um DbContext com todos os DbSets

---

### Opções Importantes do Scaffold

#### 1. Especificar Pasta de Saída (`-OutputDir`)

Define onde as classes de entidade serão criadas:

```powershell
Scaffold-DbContext "Connection String" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models
```
→ Classes criadas na pasta `Models`

#### 2. Especificar Pasta do Context (`-ContextDir`)

Define onde o DbContext será criado:

```powershell
Scaffold-DbContext "Connection String" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir Data
```
→ Entidades em `Models`, DbContext em `Data`

#### 3. Dar Nome ao Context (`-Context`)

Define o nome do DbContext gerado:

```powershell
Scaffold-DbContext "Connection String" Microsoft.EntityFrameworkCore.SqlServer -Context LojaDbContext
```
→ Cria `LojaDbContext` em vez do nome padrão

#### 4. Gerar Apenas Algumas Tabelas (`-Tables`)

Se só queres gerar classes para tabelas específicas:

```powershell
Scaffold-DbContext "Connection String" Microsoft.EntityFrameworkCore.SqlServer -Tables Clientes, Produtos, Categorias
```
→ Só gera classes para essas 3 tabelas

#### 5. Usar Data Annotations (`-DataAnnotations`)

Por defeito, o Scaffold usa Fluent API. Para usar Data Annotations:

```powershell
Scaffold-DbContext "Connection String" Microsoft.EntityFrameworkCore.SqlServer -DataAnnotations
```

#### 6. Forçar Sobrescrita (`-Force`)

Se já existem ficheiros e queres sobrescrever:

```powershell
Scaffold-DbContext "Connection String" Microsoft.EntityFrameworkCore.SqlServer -Force
```

⚠️ **Cuidado:** Isto apaga alterações manuais que tenhas feito!

---

### Exemplo Completo com Todas as Opções

```powershell
Scaffold-DbContext "Server=localhost;Database=MinhaLoja;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models/Entities -ContextDir Data -Context LojaDbContext -DataAnnotations -Tables Clientes, Produtos, Categorias, Encomendas
```

Este comando:
- Liga à BD `MinhaLoja`
- Cria entidades na pasta `Models/Entities`
- Cria o context na pasta `Data`
- Nomeia o context como `LojaDbContext`
- Usa Data Annotations (em vez de Fluent API)
- Só gera classes para as 4 tabelas especificadas

---

### O que é Gerado pelo Scaffold?

#### 1. Classes de Entidade (uma por tabela)

```csharp
// Gerado automaticamente para a tabela "Clientes"
public partial class Cliente
{
    public int Id { get; set; }
    
    [StringLength(100)]
    public string Nome { get; set; }
    
    [StringLength(150)]
    public string Email { get; set; }
    
    // Propriedade de navegação (relação com Encomendas)
    public virtual ICollection<Encomenda> Encomendas { get; set; } = new List<Encomenda>();
}
```

#### 2. DbContext

```csharp
// Gerado automaticamente
public partial class LojaDbContext : DbContext
{
    public LojaDbContext(DbContextOptions<LojaDbContext> options)
        : base(options)
    {
    }

    public virtual DbSet<Cliente> Clientes { get; set; }
    public virtual DbSet<Produto> Produtos { get; set; }
    public virtual DbSet<Categoria> Categorias { get; set; }
    public virtual DbSet<Encomenda> Encomendas { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Configurações de relações, índices, etc.
        modelBuilder.Entity<Cliente>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.Property(e => e.Nome).HasMaxLength(100);
            // ... mais configurações
        });
    }
}
```

---

### Classes Parciais (Partial Classes)

Reparaste que as classes geradas são `partial`? Isto é **muito importante**!

```csharp
public partial class Cliente  // ← "partial" permite estender a classe
{
    // Código gerado pelo Scaffold
}
```

**Porquê partial?**

Porque se precisares de adicionar código extra (métodos, propriedades calculadas, etc.), **não deves editar os ficheiros gerados**! Em vez disso, crias outro ficheiro com a mesma classe partial:

```csharp
// Ficheiro: Cliente.cs (gerado pelo Scaffold - NÃO EDITAR!)
public partial class Cliente
{
    public int Id { get; set; }
    public string Nome { get; set; }
    public string Email { get; set; }
}

// Ficheiro: ClienteExtensions.cs (criado por ti - podes editar!)
public partial class Cliente
{
    // Propriedade calculada
    public string NomeFormatado => Nome?.ToUpper();
    
    // Método personalizado
    public bool EmailValido()
    {
        return !string.IsNullOrEmpty(Email) && Email.Contains("@");
    }
}
```

**Vantagem:** Quando executares o Scaffold novamente com `-Force`, as tuas alterações no segundo ficheiro **não são perdidas**!

---

### Atualizar o Modelo após Alterações na BD

Se a base de dados for alterada (novas tabelas, novas colunas, etc.), tens duas opções:

#### Opção 1: Executar Scaffold Novamente

```powershell
Scaffold-DbContext "Connection String" Microsoft.EntityFrameworkCore.SqlServer -Force
```

⚠️ **Atenção:** Isto sobrescreve tudo! As tuas alterações manuais são perdidas (exceto em ficheiros partial separados).

#### Opção 2: Atualizar Manualmente

Se fizeste muitas personalizações, pode ser melhor atualizar as classes manualmente.

---

### Providers para Outras Bases de Dados

O Scaffold funciona com várias bases de dados. Só precisas de mudar o **provider**:

| Base de Dados | Provider (Pacote NuGet) |
|---------------|------------------------|
| SQL Server | `Microsoft.EntityFrameworkCore.SqlServer` |
| PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` |
| MySQL | `Pomelo.EntityFrameworkCore.MySql` |
| SQLite | `Microsoft.EntityFrameworkCore.Sqlite` |
| Oracle | `Oracle.EntityFrameworkCore` |

**Exemplo com PostgreSQL:**
```powershell
# Instalar o provider
Install-Package Npgsql.EntityFrameworkCore.PostgreSQL

# Scaffold
Scaffold-DbContext "Host=localhost;Database=minhaloja;Username=user;Password=pass" Npgsql.EntityFrameworkCore.PostgreSQL
```

---

### Usando CLI do .NET (Alternativa)

Se preferires usar a linha de comandos em vez do Package Manager Console:

```bash
# Scaffold básico
dotnet ef dbcontext scaffold "Connection String" Microsoft.EntityFrameworkCore.SqlServer

# Com opções
dotnet ef dbcontext scaffold "Connection String" Microsoft.EntityFrameworkCore.SqlServer --output-dir Models --context-dir Data --context LojaDbContext --data-annotations --table Clientes --table Produtos
```

**Diferenças na sintaxe:**
| Package Manager Console | .NET CLI |
|------------------------|----------|
| `-OutputDir` | `--output-dir` |
| `-ContextDir` | `--context-dir` |
| `-Context` | `--context` |
| `-DataAnnotations` | `--data-annotations` |
| `-Tables` | `--table` (repetir para cada tabela) |
| `-Force` | `--force` |

---

### Resumo dos Comandos Scaffold

| Comando/Opção | Descrição |
|---------------|-----------|
| `Scaffold-DbContext` | Comando principal para gerar código |
| `-OutputDir` | Pasta para as entidades |
| `-ContextDir` | Pasta para o DbContext |
| `-Context` | Nome do DbContext |
| `-Tables` | Tabelas específicas a gerar |
| `-DataAnnotations` | Usar annotations em vez de Fluent API |
| `-Force` | Sobrescrever ficheiros existentes |
| `-NoOnConfiguring` | Não gerar método OnConfiguring |

---

### Boas Práticas com Scaffold

1. **Não edites ficheiros gerados diretamente** – usa classes partial separadas
2. **Usa `-OutputDir` e `-ContextDir`** – mantém o projeto organizado
3. **Especifica apenas as tabelas que precisas** – com `-Tables`
4. **Guarda o comando usado** – num ficheiro README ou script, para repetir facilmente
5. **Usa controlo de versões (Git)** – antes de executar `-Force`, faz commit

---

## Data Annotations

### O que são?

As **Data Annotations** (Anotações de Dados) são **atributos** que colocas por cima das propriedades das tuas classes para definir regras e configurações. São uma forma simples e poderosa de "decorar" as tuas classes com informações adicionais.

**Analogia simples:**
Imagina que as Data Annotations são como etiquetas que colas nas propriedades. Cada etiqueta diz algo importante, como "este campo é obrigatório" ou "este campo tem no máximo 50 caracteres".

### Para que servem?

1. **Validação de dados** – definir regras que os dados devem cumprir
2. **Configurar a base de dados** – definir chaves primárias, tamanhos de colunas, etc.
3. **Definir relações** – indicar como as tabelas se relacionam entre si
4. **Personalizar nomes** – dar nomes diferentes às tabelas/colunas na BD

### Como se escrevem?

As annotations são escritas **por cima** da propriedade, dentro de **parênteses retos** `[ ]`.

```csharp
public class Produto
{
    [Key]                           // Esta é uma Data Annotation
    public int Id { get; set; }
    
    [Required]                      // Esta também
    [MaxLength(100)]                // E esta
    public string Nome { get; set; }
}
```

### Data Annotations Mais Comuns

#### Para Chaves e Identificação

| Annotation | O que faz | Exemplo |
|------------|-----------|---------|
| `[Key]` | Define a propriedade como chave primária | `[Key] public int Id { get; set; }` |
| `[DatabaseGenerated]` | Define como o valor é gerado (auto-incremento, etc.) | `[DatabaseGenerated(DatabaseGeneratedOption.Identity)]` |

#### Para Validação

| Annotation | O que faz | Exemplo |
|------------|-----------|---------|
| `[Required]` | Campo obrigatório (não pode ser nulo) | `[Required] public string Nome { get; set; }` |
| `[MaxLength(n)]` | Tamanho máximo de caracteres | `[MaxLength(50)] public string Nome { get; set; }` |
| `[MinLength(n)]` | Tamanho mínimo de caracteres | `[MinLength(3)] public string Nome { get; set; }` |
| `[StringLength(n)]` | Define tamanho máximo (similar a MaxLength) | `[StringLength(100)] public string Descricao { get; set; }` |
| `[Range(min, max)]` | Define intervalo de valores permitidos | `[Range(0, 1000)] public decimal Preco { get; set; }` |
| `[EmailAddress]` | Valida se é um email válido | `[EmailAddress] public string Email { get; set; }` |
| `[Phone]` | Valida se é um telefone válido | `[Phone] public string Telefone { get; set; }` |

#### Para Personalização da Base de Dados

| Annotation | O que faz | Exemplo |
|------------|-----------|---------|
| `[Table("nome")]` | Define o nome da tabela na BD | `[Table("Produtos")] public class Produto` |
| `[Column("nome")]` | Define o nome da coluna na BD | `[Column("preco_unitario")] public decimal Preco { get; set; }` |
| `[NotMapped]` | Ignora a propriedade (não cria coluna) | `[NotMapped] public int IdadeCalculada { get; set; }` |

#### Para Relações

| Annotation | O que faz | Exemplo |
|------------|-----------|---------|
| `[ForeignKey("nome")]` | Define chave estrangeira | `[ForeignKey("CategoriaId")] public Categoria Categoria { get; set; }` |

### Exemplo Completo

```csharp
[Table("Produtos")]  // Nome da tabela na BD
public class Produto
{
    [Key]  // Chave primária
    public int Id { get; set; }
    
    [Required(ErrorMessage = "O nome é obrigatório")]  // Obrigatório com mensagem de erro
    [MaxLength(100)]  // Máximo 100 caracteres
    public string Nome { get; set; }
    
    [StringLength(500)]  // Máximo 500 caracteres
    public string Descricao { get; set; }
    
    [Required]
    [Range(0.01, 99999.99, ErrorMessage = "Preço deve estar entre 0.01 e 99999.99")]
    [Column("preco_unitario")]  // Nome da coluna na BD será "preco_unitario"
    public decimal Preco { get; set; }
    
    [NotMapped]  // Esta propriedade NÃO vai para a base de dados
    public string PrecoFormatado => $"{Preco:C}";  // Apenas usada no código
    
    // Relação com Categoria
    public int CategoriaId { get; set; }  // Chave estrangeira
    
    [ForeignKey("CategoriaId")]
    public Categoria Categoria { get; set; }  // Propriedade de navegação
}
```

---

## LINQ (Language Integrated Query)

### O que é LINQ?

**LINQ** significa **Language Integrated Query**, ou seja, "Consulta Integrada na Linguagem". É uma funcionalidade super poderosa do C# que permite fazer consultas (queries) a dados de uma forma muito mais simples e legível.

**Analogia simples:**
Imagina que tens uma lista de compras com 100 itens e queres encontrar todos os produtos que custam menos de 5€. Sem LINQ, terias de usar ciclos `for` ou `foreach` e condições `if`. Com LINQ, escreves quase como se estivesses a "perguntar" diretamente aos dados!

### Porquê usar LINQ?

#### Sem LINQ (forma tradicional):
```csharp
List<Produto> produtosBaratos = new List<Produto>();

foreach (var produto in produtos)
{
    if (produto.Preco < 5)
    {
        produtosBaratos.Add(produto);
    }
}
```

#### Com LINQ (muito mais simples!):
```csharp
var produtosBaratos = produtos.Where(p => p.Preco < 5).ToList();
```

Vês a diferença? 😊

---

### Vantagens do LINQ

| Vantagem | Descrição |
|----------|-----------|
| **Sintaxe simples** | Mesma sintaxe para consultar listas, arrays, bases de dados, XML, etc. |
| **Legibilidade** | Código mais fácil de ler e entender |
| **Menos erros** | Menos código = menos possibilidade de bugs |
| **IntelliSense** | O Visual Studio ajuda-te a escrever as queries |
| **Tipagem forte** | Erros são detetados em tempo de compilação |

---

### Conceitos Básicos de LINQ

#### 1. Fonte de Dados

É a **coleção de dados** que queres consultar. Pode ser:
- Um **array** (ex: `int[] numeros`)
- Uma **lista** (ex: `List<Produto>`)
- Uma **tabela da base de dados** (ex: `DbSet<Cliente>`)

#### 2. Consulta (Query)

É o **conjunto de operações** que defines para filtrar, ordenar ou transformar os dados.

#### 3. Execução

É quando a consulta é **efetivamente executada** e os dados são obtidos.

---

### IEnumerable vs IQueryable

Esta é uma distinção **muito importante**:

#### `IEnumerable<T>` - Dados em Memória

- Usado quando os dados já estão **carregados na memória** (listas, arrays)
- A consulta é executada **no C#/aplicação**
- Todos os dados são trazidos para memória primeiro, depois filtrados

```csharp
List<Produto> produtos = GetProdutos();  // Dados em memória

IEnumerable<Produto> resultado = produtos.Where(p => p.Preco > 10);
// ↑ Filtro executado em C#, na memória
```

#### `IQueryable<T>` - Dados Externos (Base de Dados)

- Usado quando os dados estão numa **fonte externa** (como base de dados via Entity Framework)
- A consulta é **traduzida para SQL** e executada na base de dados
- Muito mais eficiente! Só traz os dados que precisas

```csharp
// Dados na base de dados (via Entity Framework)
IQueryable<Produto> resultado = _context.Produtos.Where(p => p.Preco > 10);
// ↑ É traduzido para: SELECT * FROM Produtos WHERE Preco > 10
// A base de dados faz o filtro, não o C#!
```

#### Tabela Comparativa

| Característica | IEnumerable<T> | IQueryable<T> |
|----------------|----------------|---------------|
| **Fonte de dados** | Memória (listas, arrays) | Externa (base de dados) |
| **Onde executa** | Na aplicação (C#) | Na fonte de dados (SQL) |
| **Performance** | Traz tudo para memória | Só traz o necessário |
| **Uso típico** | Coleções locais | Entity Framework |

---

### Métodos LINQ Mais Usados

#### Filtrar Dados

| Método | O que faz | Exemplo |
|--------|-----------|---------|
| `Where()` | Filtra elementos por condição | `produtos.Where(p => p.Preco > 10)` |
| `First()` | Retorna o primeiro elemento | `produtos.First()` |
| `FirstOrDefault()` | Retorna o primeiro ou null | `produtos.FirstOrDefault(p => p.Id == 5)` |
| `Single()` | Retorna único elemento (erro se houver mais) | `produtos.Single(p => p.Id == 5)` |
| `SingleOrDefault()` | Retorna único ou null | `produtos.SingleOrDefault(p => p.Id == 5)` |

#### Ordenar Dados

| Método | O que faz | Exemplo |
|--------|-----------|---------|
| `OrderBy()` | Ordena ascendente | `produtos.OrderBy(p => p.Nome)` |
| `OrderByDescending()` | Ordena descendente | `produtos.OrderByDescending(p => p.Preco)` |
| `ThenBy()` | Ordenação secundária | `produtos.OrderBy(p => p.Categoria).ThenBy(p => p.Nome)` |

#### Transformar Dados

| Método | O que faz | Exemplo |
|--------|-----------|---------|
| `Select()` | Projeta/transforma elementos | `produtos.Select(p => p.Nome)` |
| `SelectMany()` | Achata coleções aninhadas | `categorias.SelectMany(c => c.Produtos)` |

#### Agregar Dados

| Método | O que faz | Exemplo |
|--------|-----------|---------|
| `Count()` | Conta elementos | `produtos.Count()` |
| `Sum()` | Soma valores | `produtos.Sum(p => p.Preco)` |
| `Average()` | Calcula média | `produtos.Average(p => p.Preco)` |
| `Max()` | Valor máximo | `produtos.Max(p => p.Preco)` |
| `Min()` | Valor mínimo | `produtos.Min(p => p.Preco)` |

#### Verificar Condições

| Método | O que faz | Exemplo |
|--------|-----------|---------|
| `Any()` | Verifica se existe algum | `produtos.Any(p => p.Preco > 100)` |
| `All()` | Verifica se todos cumprem | `produtos.All(p => p.Preco > 0)` |
| `Contains()` | Verifica se contém elemento | `produtos.Contains(produto)` |

#### Outros Úteis

| Método | O que faz | Exemplo |
|--------|-----------|---------|
| `Take()` | Pega os primeiros N elementos | `produtos.Take(10)` |
| `Skip()` | Salta os primeiros N elementos | `produtos.Skip(5)` |
| `Distinct()` | Remove duplicados | `nomes.Distinct()` |
| `ToList()` | Converte para Lista | `produtos.Where(...).ToList()` |
| `ToArray()` | Converte para Array | `produtos.Where(...).ToArray()` |

---

### Exemplos Práticos Completos

```csharp
// Lista de produtos
var produtos = _context.Produtos;

// 1. Buscar todos os produtos com preço maior que 50€, ordenados por nome
var resultado1 = produtos
    .Where(p => p.Preco > 50)
    .OrderBy(p => p.Nome)
    .ToList();

// 2. Buscar os 5 produtos mais caros
var resultado2 = produtos
    .OrderByDescending(p => p.Preco)
    .Take(5)
    .ToList();

// 3. Verificar se existe algum produto sem stock
bool existeSemStock = produtos.Any(p => p.Stock == 0);

// 4. Calcular o preço total de todos os produtos
decimal precoTotal = produtos.Sum(p => p.Preco);

// 5. Buscar apenas os nomes dos produtos (projeção)
var nomesDosProdutos = produtos
    .Select(p => p.Nome)
    .ToList();

// 6. Buscar produto por ID
var produto = produtos.FirstOrDefault(p => p.Id == 5);

// 7. Paginação - página 2 com 10 itens por página
var pagina2 = produtos
    .Skip(10)    // Salta os primeiros 10 (página 1)
    .Take(10)    // Pega os próximos 10
    .ToList();
```

---

### Deferred Execution (Execução Diferida)

#### O que é?

Quando defines uma query LINQ, ela **NÃO é executada imediatamente**. A execução só acontece quando **realmente precisas dos dados** (quando iteras sobre eles ou chamas `.ToList()`, `.Count()`, etc.).

**Analogia:**
É como fazer uma lista de compras. Escrever a lista não significa que já compraste os produtos. Só quando vais ao supermercado (iteras) é que efetivamente "executas" a lista.

#### Exemplo:

```csharp
// 1. Define a query (ainda NÃO foi executada!)
var query = produtos.Where(p => p.Preco > 10);

// Neste ponto, nenhuma consulta à BD foi feita ainda!

// 2. Query é executada quando:
foreach (var p in query)  // Ao iterar
{
    Console.WriteLine(p.Nome);
}

// OU quando chamas:
var lista = query.ToList();      // ToList() força execução
var total = query.Count();       // Count() força execução
var primeiro = query.First();    // First() força execução
```

#### Vantagens:
- Podes construir queries complexas passo a passo
- A query só é executada quando necessário
- Podes reutilizar e modificar queries

---

### Immediate Execution (Execução Imediata)

#### O que é?

Alguns métodos LINQ forçam a execução **imediata** da query. Assim que os chamas, a consulta é executada e os dados são obtidos.

#### Métodos que forçam execução imediata:

| Método | Execução |
|--------|----------|
| `ToList()` | Imediata |
| `ToArray()` | Imediata |
| `Count()` | Imediata |
| `First()` / `FirstOrDefault()` | Imediata |
| `Single()` / `SingleOrDefault()` | Imediata |
| `Sum()`, `Average()`, `Max()`, `Min()` | Imediata |
| `Any()`, `All()` | Imediata |

#### Exemplo:

```csharp
// Execução IMEDIATA - a query é executada agora!
var lista = produtos.Where(p => p.Preco > 10).ToList();

// Execução IMEDIATA - conta agora!
int total = produtos.Count();

// Execução IMEDIATA - busca o primeiro agora!
var primeiro = produtos.First();
```

---

### Resumo Final

| Conceito | Descrição |
|----------|-----------|
| **LINQ** | Forma elegante de consultar dados em C# |
| **IEnumerable** | Para dados em memória |
| **IQueryable** | Para dados externos (BD) - traduz para SQL |
| **Deferred Execution** | Query só executa quando precisas dos dados |
| **Immediate Execution** | Query executa imediatamente (ToList, Count, etc.) |

---

💡 **Dica de estudo:** Pratica escrevendo queries LINQ! Cria uma lista de produtos e tenta fazer diferentes filtros, ordenações e transformações. É a melhor forma de aprender! 

