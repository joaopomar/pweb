# **Resumo - ASP.NET Core 8, Blazor e Desenvolvimento Web**

---

## ASP.NET Core 8

**O que é?**  
O ASP.NET Core 8 é uma **framework da Microsoft** criada para desenvolver aplicações web modernas. Pensa nela como uma "caixa de ferramentas" que os programadores usam para construir websites e APIs.

**Características principais:**
- É **baseado em eventos** (ou seja, responde a ações do utilizador, como cliques ou envio de formulários)
- Suporta várias linguagens de programação: **C#** (a mais usada), **F#** e **VB.NET**
- É **open-source** (código aberto) e **multiplataforma** (funciona em Windows, Linux e macOS)

---

## Blazor

**O que é?**  
O Blazor é uma tecnologia que permite usar **C# e .NET para escrever o frontend** (a parte visual) das aplicações web. Antes do Blazor, era obrigatório usar JavaScript para o frontend - agora podemos usar C# tanto no frontend como no backend!

**Existem quatro variantes principais do Blazor:**

1. **Blazor Server** - O código corre no servidor
2. **Blazor WebAssembly (WASM)** - O código corre diretamente no browser do utilizador
3. **Blazor Web App (Auto)** - Começa com Server e transita para WebAssembly (novo no .NET 8)
4. **Blazor Hybrid** - Blazor dentro de aplicações nativas (MAUI, WPF, Windows Forms)

**Porquê o Blazor é importante?**
- Permite desenvolver **aplicações de página única (SPA)** - websites que não precisam de recarregar a página toda quando navegas
- **Blazor WASM foi revolucionário** porque permitiu, pela primeira vez, correr código .NET diretamente no browser do utilizador
- **Blazor Hybrid com .NET MAUI** permite criar aplicações nativas para **Windows, Android, iOS e macOS** com o mesmo código

---

## REST (Representational State Transfer)

**O que é?**  
REST é um conjunto de **princípios e regras** para criar APIs (interfaces de comunicação entre aplicações). Imagina que é como um "protocolo de conversação" entre aplicações - define como devem "falar" umas com as outras.

**Para que serve?**
- Permite criar **serviços HTTP e APIs** com interfaces bem definidas
- Possibilita a **comunicação entre aplicações** diferentes (por exemplo, uma app de telemóvel a comunicar com um servidor)

---

## Novidades introduzidas no C# 12 e .NET 8

O C# 12 (que vem com o .NET 8) trouxe várias funcionalidades novas para tornar o código mais simples e legível:

1. **Construtores primários** - Simplifica a definição de construtores (o código que inicializa um objeto). Em vez de escrever várias linhas, podes definir tudo numa só linha.

2. **Expressões de coleção** - Simplifica a criação de listas e arrays. Por exemplo, em vez de `new List<int>() { 1, 2, 3 }`, podes escrever simplesmente `[1, 2, 3]`.

3. **Parâmetros Lambda padrão** - Permite definir valores padrão em funções lambda (funções pequenas definidas com `=>`), tornando o código mais flexível.

4. **Alias de qualquer tipo** - Podes dar um nome mais simples a tipos complexos. Por exemplo, dar o nome `Coordenadas` a `(double latitude, double longitude)`.

---

## Blazor Server

**O que é?**  
No Blazor Server, toda a **lógica da aplicação é executada no servidor**. O browser do utilizador apenas mostra a interface - todo o "cérebro" está no servidor.

**Como funciona a comunicação?**  
Utiliza uma ligação **SignalR** (uma tecnologia de comunicação em tempo real) para manter o browser sempre sincronizado com o servidor.

### Como funciona o Blazor Server? (Passo a passo)

1. **Quando acedes ao website:** O servidor envia uma página HTML simples que inclui código JavaScript
2. **Estabelece ligação:** Esse JavaScript cria uma ligação SignalR entre o teu browser e o servidor
3. **Interação:** Quando clicas num botão ou fazes qualquer ação, essa informação é enviada ao servidor
4. **Resposta:** O servidor processa o evento e envia de volta apenas as alterações necessárias
5. **Atualização:** O browser atualiza o DOM (a estrutura da página) com essas alterações

**Vantagens:**
- ✅ **Mais seguro** - A lógica está toda no servidor, não exposta ao utilizador
- ✅ **Carregamento inicial rápido** - O browser recebe pouco código

**Desvantagens:**
- ❌ **Latência** - Pode haver atrasos se a ligação à internet for lenta
- ❌ **Depende do servidor** - Se o servidor estiver sobrecarregado, a aplicação fica lenta

---

## Blazor WebAssembly (WASM)

**O que é?**  
O Blazor WebAssembly é **executado inteiramente no browser** do utilizador. Usa a tecnologia **WebAssembly** para compilar e executar código .NET diretamente no browser.

**O que é WebAssembly?**  
É uma tecnologia que permite executar código de alto desempenho no browser. Imagina que transforma o teu browser numa mini-máquina capaz de correr programas complexos.

**O que é compilação AOT?**  
AOT significa "Ahead-of-Time" (Antes do Tempo). O código é compilado antes de ser enviado ao browser, tornando a execução mais rápida.

### Como funciona o Blazor WebAssembly? (Passo a passo)

1. **Download inicial:** O servidor envia todos os ficheiros necessários, incluindo o runtime WebAssembly e os assemblies .NET
2. **Execução local:** O código corre diretamente no browser do utilizador
3. **Interface:** O Blazor trata da renderização da interface e das interações
4. **Comunicação:** Se precisar de dados do servidor, faz chamadas HTTP (como qualquer website normal)

**Vantagens:**
- ✅ **Funciona offline** - Depois de carregado, não precisa do servidor
- ✅ **Sem latência** - Tudo corre localmente

**Desvantagens:**
- ❌ **Download inicial grande** - Demora mais a carregar pela primeira vez
- ❌ **Código exposto** - O código está no browser do utilizador

---

## Blazor Web App (Auto Render Mode)

**O que é?**  
O Blazor Web App com modo Auto é a **combinação inteligente do Blazor Server e do Blazor WebAssembly** introduzida no .NET 8. Aproveita os pontos fortes de ambas as tecnologias para oferecer melhor desempenho e flexibilidade.

### Como funciona o Blazor Web App (Auto)? (Passo a passo)

1. **Início:** A página inicial é servida pelo servidor (como no Blazor Server)
2. **Download em segundo plano:** Enquanto usas a aplicação, o WebAssembly é descarregado
3. **Transição:** Quando o WebAssembly está pronto, assume a renderização
4. **Funcionamento:** A partir daí, a aplicação funciona maioritariamente no browser, reduzindo a comunicação com o servidor

**Benefícios:**
- ✅ Carregamento inicial rápido (servidor)
- ✅ Boa performance depois de carregado (WebAssembly)
- ✅ Melhor escalabilidade (menos carga no servidor)

---

## Blazor Hybrid

**O que é?**  
O Blazor Hybrid permite executar **componentes Blazor dentro de aplicações nativas** (.NET MAUI, WPF, Windows Forms). O código Blazor corre localmente no dispositivo através de um **WebView nativo** - não há servidor web envolvido!

**Imagina assim:** É como ter uma "janela de browser" dentro de uma aplicação nativa, onde correm os teus componentes Blazor com acesso total às funcionalidades do dispositivo.

### Como funciona o Blazor Hybrid? (Passo a passo)

1. **Aplicação nativa:** Crias uma app nativa (MAUI, WPF, etc.)
2. **BlazorWebView:** Adicionas um componente BlazorWebView à interface
3. **Execução local:** Os componentes Blazor correm diretamente no dispositivo
4. **Acesso nativo:** Podes aceder a APIs nativas (câmara, GPS, ficheiros, etc.)

**Benefícios:**
- ✅ **Reutilização de código** - Os mesmos componentes Blazor funcionam na web e em apps nativas
- ✅ **Acesso a APIs nativas** - Funcionalidades do dispositivo disponíveis
- ✅ **Performance** - Corre localmente, sem latência de rede
- ✅ **Offline por defeito** - Não depende de ligação à internet

---

## .NET MAUI (Multi-platform App UI)

**O que é?**  
O .NET MAUI é uma **framework para criar aplicações nativas** que funcionam em múltiplas plataformas: **iOS, Android, Windows e macOS** - tudo com o **mesmo código**!

**Imagina assim:** Em vez de escreveres uma aplicação para Android, outra para iPhone, e outra para Windows, escreves **uma vez** e funciona em todas.

**Características principais:**
- **Arquitetura flexível e extensível** - Fácil de adaptar e expandir
- **Padrão MVVM (Model-View-ViewModel)** - Separa a interface (o que vês) da lógica (o que faz), tornando o código mais organizado. Também suporta MVU (Model-View-Update) como alternativa.
- **Sistema de projetos simplificado** - Um único projeto para todas as plataformas
- **Hot Reload** - Vês as alterações em tempo real sem reiniciar a aplicação

---

## Razor Class Library (RCL)

**O que é?**  
Uma Razor Class Library é uma **biblioteca que encapsula componentes de interface**. Pensa nela como uma "caixa" onde guardas pedaços de interface que podes reutilizar em vários projetos.

**O que pode conter?**
- Componentes Razor (pedaços de interface reutilizáveis)
- Razor Pages (páginas web)
- Views (vistas/templates)

**Para que serve?**  
Para **reutilizar código**! Em vez de copiar e colar o mesmo botão ou formulário em vários projetos, crias uma vez na RCL e usas onde precisares.

**No .NET 8:**  
Combinando RCL com Blazor Web e Blazor MAUI, consegues criar aplicações híbridas onde o **mesmo código corre num browser ou em dispositivos nativos**!

---

## Desenvolvimento Híbrido com Blazor Web, Blazor MAUI e RCL

**Conceito principal:**  
Escreves **um único código** que pode ser executado em diversas plataformas, poupando tempo e esforço.

**Como funciona na prática:**
1. Crias os **componentes de interface numa RCL**
2. Usas esses componentes no **Blazor Web** (para websites)
3. Usas os **mesmos componentes** no **Blazor MAUI** (para apps nativas)

**Resultado:** Uma única base de código que funciona em browsers, telemóveis, tablets e computadores!

---

## Arquiteturas para Desenvolvimento Web

As arquiteturas definem **como organizar o código** de uma aplicação. Uma boa arquitetura torna o código mais fácil de manter, testar e expandir.

### 1. Arquitetura N-Tier (Arquitetura em Camadas)

**O que é?**  
É uma forma de dividir uma aplicação em **camadas separadas**, cada uma com uma responsabilidade específica. Imagina um bolo de camadas - cada camada tem o seu sabor e função!

**Para que serve?**
- Torna o código mais **modular** (em pedaços independentes)
- Facilita a **manutenção** (se algo partir, sabes onde procurar)
- Permite **separar responsabilidades** (cada camada faz uma coisa)

**As três camadas principais:**

1. **Presentation Layer (Camada de Apresentação)**
   - **O que faz:** Mostra informação ao utilizador e recebe os seus inputs
   - **Exemplo:** Botões, formulários, páginas web, interfaces gráficas
   - **Responsabilidade:** Transformar o que o utilizador quer fazer em pedidos que a aplicação entende

2. **Business Logic Layer (Camada de Lógica de Negócio)**
   - **O que faz:** Contém as regras e funcionalidades principais da aplicação
   - **Exemplo:** Validar se um email está correto, calcular preços com descontos, verificar se um utilizador pode fazer uma ação
   - **Responsabilidade:** Fazer validações, cálculos, gerir fluxos de trabalho e garantir a integridade dos dados

3. **Data Access Layer (Camada de Acesso a Dados)**
   - **O que faz:** Comunica com a base de dados
   - **Exemplo:** Guardar um novo utilizador, procurar produtos, atualizar informações
   - **Responsabilidade:** Fornecer uma interface para consultar, inserir, atualizar ou eliminar dados

**Exemplo prático:**  
Quando fazes login num website:
1. A **Presentation Layer** mostra o formulário de login e recebe o email/password
2. A **Business Logic Layer** verifica se os dados estão corretos
3. A **Data Access Layer** vai à base de dados confirmar se o utilizador existe

---

### 2. Clean Architecture (Arquitetura Limpa)

**O que é?**  
É um padrão de design que organiza o código em **componentes independentes, testáveis e reutilizáveis**. O objetivo é que o código seja fácil de manter e evoluir.

**Princípio fundamental:**  
As camadas internas não devem conhecer as camadas externas. O "núcleo" da aplicação (regras de negócio) é independente de detalhes como bases de dados ou interfaces.

**Benefícios:**
- ✅ Código mais fácil de **testar**
- ✅ Mais simples **adicionar funcionalidades**
- ✅ Mais fácil **alterar tecnologias** (mudar de base de dados, por exemplo)
- ✅ **Manutenção simplificada**

---

### 3. Micro-Frontends e Micro-Serviços

**Conceito base:**  
Dividir uma aplicação grande em **pedaços pequenos e independentes** que trabalham em conjunto.

**Micro-Frontend:**  
Divide o **frontend** (interface) em partes mais pequenas e independentes.  
*Exemplo:* Num site de e-commerce, a secção do carrinho pode ser um micro-frontend, a secção de produtos outro, etc.

**Micro-Serviço:**  
Divide o **backend** (servidor) em serviços pequenos e independentes.  
*Exemplo:* Um serviço só para pagamentos, outro só para envio de emails, outro só para gestão de utilizadores.

**Objetivos comuns:**

1. **Acoplamento fraco** - Cada parte funciona de forma independente. Se uma falhar, as outras continuam a funcionar.

2. **Autonomia** - Equipas diferentes podem trabalhar em partes diferentes sem precisar de coordenar tudo.

3. **Escalabilidade** - Podes aumentar recursos só na parte que precisa. Se o serviço de pagamentos está sobrecarregado, só esse é escalado.

**Quando usar?**  
Recomendado para **projetos grandes e complexos** que precisam de modularidade. Ideal quando há várias equipas a trabalhar no mesmo projeto.

**Benefícios:**
- ✅ Equipas trabalham de forma autónoma
- ✅ Melhor desempenho e estabilidade
- ✅ Se uma parte falhar, as outras continuam a funcionar

---

## API (Application Programming Interface)

**O que é uma API?**  
Uma API é como um **mensageiro** ou **tradutor** que permite que diferentes aplicações comuniquem entre si. Imagina que queres pedir comida através de uma app - a app do teu telemóvel "fala" com o servidor do restaurante através de uma API.

**Definição técnica:**  
É um conjunto de **regras, protocolos e ferramentas** que definem como diferentes programas podem comunicar e trocar informações.

**Tecnologias comuns:**
- **HTTP** (Hypertext Transfer Protocol) - O "idioma" da internet
- **JSON** (JavaScript Object Notation) - Formato para estruturar dados de forma legível

**Porque são importantes?**
- Permitem que aplicações diferentes "conversem" entre si
- Facilitam a integração de serviços (ex: fazer login com Google)
- Permitem criar aplicações modulares

---

## REST (Representational State Transfer)

**O que é?**  
REST é um **estilo arquitetural** (conjunto de regras e princípios) para criar APIs. Uma API que segue estas regras é chamada de **API RESTful**.

**Analogia simples:**  
Imagina o REST como as regras de etiqueta num restaurante. Há formas específicas de pedir (GET), de fazer uma encomenda nova (POST), de alterar o pedido (PUT) e de cancelar (DELETE). Todos seguem as mesmas regras, por isso a comunicação funciona!

---

### Os 6 Princípios/Restrições do REST

Para uma API ser considerada RESTful, deve seguir estes princípios:

| Princípio | O que significa | Exemplo prático |
|-----------|-----------------|-----------------|
| **1. Cliente-Servidor** | O cliente (frontend) e servidor (backend) são independentes | A app do telemóvel não precisa de saber como o servidor funciona internamente |
| **2. Stateless (Sem Estado)** | O servidor não guarda informação entre pedidos | Cada pedido inclui o token de autenticação - o servidor não "lembra" quem és |
| **3. Cacheable** | As respostas podem ser guardadas em cache para melhor performance | Lista de países pode ser guardada no browser - não muda frequentemente |
| **4. Interface Uniforme** | Todos os recursos são acedidos da mesma forma padronizada | Todos os endpoints usam os mesmos verbos HTTP e formato de resposta |
| **5. Sistema em Camadas** | Pode haver camadas intermédias (proxies, load balancers) | O cliente não sabe se está a falar diretamente com o servidor ou com um proxy |
| **6. Code on Demand** *(opcional)* | O servidor pode enviar código executável ao cliente | Enviar JavaScript para o browser executar |

---

### Os Verbos HTTP (Métodos)

| Verbo | O que faz | É Idempotente? | Tem Body? | Exemplo |
|-------|-----------|----------------|-----------|---------|
| **GET** | Obtém/lê dados | ✅ Sim | ❌ Não | Buscar lista de produtos |
| **POST** | Cria novos dados | ❌ Não | ✅ Sim | Criar novo utilizador |
| **PUT** | Atualiza dados (substitui tudo) | ✅ Sim | ✅ Sim | Atualizar perfil completo |
| **PATCH** | Atualiza dados (parcialmente) | ✅ Sim | ✅ Sim | Alterar só o email |
| **DELETE** | Remove dados | ✅ Sim | ❌ Não | Apagar uma conta |

**O que é "Idempotente"?**  
Significa que fazer o mesmo pedido várias vezes tem o **mesmo resultado** que fazer uma vez.
- `DELETE /produtos/123` → Apaga o produto. Chamar de novo? Continua apagado. Mesmo resultado!
- `POST /produtos` → Cria um produto. Chamar de novo? Cria OUTRO produto. Resultado diferente!

---

### Códigos de Estado HTTP (Status Codes)

Os códigos indicam o **resultado do pedido**. São agrupados por categorias:

| Categoria | Significado | Exemplos |
|-----------|-------------|----------|
| **2xx** ✅ | **Sucesso** - Tudo correu bem | 200, 201, 204 |
| **3xx** ↪️ | **Redirecionamento** - O recurso mudou de sítio | 301, 302, 304 |
| **4xx** ❌ | **Erro do Cliente** - O pedido está mal feito | 400, 401, 403, 404 |
| **5xx** 💥 | **Erro do Servidor** - O servidor falhou | 500, 502, 503 |

**Os mais importantes:**

| Código | Nome | Quando usar |
|--------|------|-------------|
| **200** | OK | Pedido bem sucedido (GET, PUT, PATCH) |
| **201** | Created | Recurso criado com sucesso (POST) |
| **204** | No Content | Sucesso mas sem conteúdo para devolver (DELETE) |
| **400** | Bad Request | Pedido mal formatado ou dados inválidos |
| **401** | Unauthorized | Não autenticado (falta fazer login) |
| **403** | Forbidden | Autenticado mas sem permissão |
| **404** | Not Found | Recurso não existe |
| **409** | Conflict | Conflito (ex: email já existe) |
| **500** | Internal Server Error | Erro genérico no servidor |

---

### Boas Práticas para URLs/Endpoints

**✅ Usar substantivos no plural (recursos):**
```
GET /produtos        ✅ Correto
GET /obterProdutos   ❌ Errado (verbo na URL)
```

**✅ Hierarquia para relações:**
```
GET /utilizadores/42/encomendas     → Encomendas do utilizador 42
GET /encomendas/100/produtos        → Produtos da encomenda 100
```

**✅ Query parameters para filtros e paginação:**
```
GET /produtos?categoria=eletronicos&preco_max=100
GET /produtos?pagina=2&limite=20
GET /produtos?ordenar=preco&direcao=asc
```

---

### Exemplo Completo de API RESTful

```
Recurso: Produtos de uma loja online

GET    /produtos              → Lista todos os produtos
GET    /produtos/123          → Devolve o produto com ID 123
POST   /produtos              → Cria um novo produto
PUT    /produtos/123          → Substitui completamente o produto 123
PATCH  /produtos/123          → Atualiza parcialmente o produto 123
DELETE /produtos/123          → Apaga o produto 123

// /produtos → O recurso (path/caminho)
// ? → Separador que indica "a partir daqui vêm os filtros"
// categoria=livros → Primeiro parâmetro (chave=valor)
// & → Separador entre parâmetros
// preco_max=50 → Segundo parâmetro

GET    /produtos?categoria=livros              → Filtra por categoria 
GET    /produtos?preco_min=10&preco_max=50     → Filtra por preço
GET    /produtos/123/reviews                   → Reviews do produto 123
POST   /produtos/123/reviews                   → Adiciona review ao produto 123
```

---

### Formato das Respostas (JSON)

**Resposta de sucesso (GET /produtos/123):**
```json
{
  "id": 123,
  "nome": "Teclado Mecânico",
  "preco": 89.99,
  "categoria": "eletronicos",
  "stock": 50
}
```

**Resposta de erro (POST /produtos com dados inválidos):**
```json
{
  "erro": "Validação falhou",
  "codigo": 400,
  "detalhes": [
    { "campo": "preco", "mensagem": "O preço deve ser maior que 0" },
    { "campo": "nome", "mensagem": "O nome é obrigatório" }
  ]
}
```

**Resposta com paginação (GET /produtos?pagina=2&limite=10):**
```json
{
  "dados": [
    { "id": 11, "nome": "Produto 11", ... },
    { "id": 12, "nome": "Produto 12", ... }
  ],
  "paginacao": {
    "pagina_atual": 2,
    "total_paginas": 5,
    "total_items": 50,
    "limite": 10
  }
}

---

## Tipos de APIs

| Tipo | Descrição | Quando usar |
|------|-----------|-------------|
| **REST** | Usa métodos HTTP, sem estado, recursos identificados por URL | Maioria das aplicações web e mobile |
| **SOAP** | Protocolo baseado em XML, mais seguro e complexo | Aplicações empresariais, bancos, seguradoras |
| **GraphQL** | Permite pedir exatamente os dados que precisas | Quando precisas de flexibilidade nas consultas |
| **gRPC** | Usa HTTP/2, muito rápido, suporta streaming | Comunicação entre micro-serviços |

**Explicação simples:**
- **REST** - O mais comum e simples. Como pedir um menu fixo no restaurante.
- **SOAP** - Mais formal e seguro. Como um contrato legal detalhado.
- **GraphQL** - Flexível. Como pedir exatamente o que queres num restaurante à la carte.
- **gRPC** - Super rápido. Como uma linha direta de comunicação.

---

## Princípios Básicos de Design de API

Para criar uma boa API, deves seguir estes princípios:

### 1. Consistência
A API deve ser **previsível**. Se `/produtos` devolve uma lista de produtos, então `/clientes` deve devolver uma lista de clientes da mesma forma. Nomenclatura, estrutura e tratamento de erros devem ser uniformes.

### 2. Statelessness (Sem Estado)
O servidor **não guarda informação** entre pedidos. Cada pedido deve conter **toda a informação necessária** para ser processado.

*Exemplo:* Se fazes login, o servidor não "lembra" que estás logado. Em cada pedido, envias um token que prova quem és.

### 3. Design Orientado a Recursos
Tudo na API é um **recurso** (produto, utilizador, encomenda). Cada recurso tem um **identificador único** (URL).

*Exemplo:*
- `/utilizadores/42` → Recurso: utilizador com ID 42
- `/produtos/abc123` → Recurso: produto com código abc123

### 4. Usar Métodos HTTP Padrão
Usa os métodos HTTP corretamente:
- **GET** → Ler/obter
- **POST** → Criar
- **PUT** → Atualizar
- **DELETE** → Eliminar

### 5. Versionamento
Inclui **versões** na API para poderes fazer atualizações sem partir aplicações existentes.

*Exemplos:*
- `/v1/produtos` → Versão 1
- `/v2/produtos` → Versão 2 (com novas funcionalidades)

---

## Autenticação e Autorização

**Diferença importante:**
- **Autenticação** = Provar quem és (login)
- **Autorização** = Verificar o que podes fazer (permissões)

**Analogia:**  
Imagina um hotel. A **autenticação** é mostrar o teu documento de identidade na receção para provar quem és. A **autorização** é o cartão do quarto que te dá acesso apenas aos espaços permitidos (o teu quarto, a piscina se está incluída, etc.).

---

### 1. OAuth 2.0 (Open Authorization)

**O que é?**  
Padrão aberto que permite fazer login através de serviços externos (Google, Facebook, GitHub, Microsoft). O utilizador não precisa de criar nova conta no teu site.

**Como funciona? (Passo a passo)**

```
1. Utilizador clica em "Login com Google"
2. É redirecionado para a página do Google
3. O utilizador autoriza a aplicação a aceder aos seus dados básicos
4. Google envia um código de autorização para a tua aplicação
5. A tua aplicação troca esse código por um Access Token
6. Com o Access Token, podes aceder aos dados autorizados do utilizador
```

**Benefícios:**
- ✅ Utilizador não precisa de lembrar mais uma password
- ✅ Mais seguro (o Google/Facebook trata da segurança)
- ✅ Experiência mais rápida para o utilizador

**Termos importantes:**
| Termo | O que é |
|-------|---------|
| **Authorization Server** | O servidor que autentica (Google, Facebook, etc.) |
| **Resource Server** | O servidor que tem os dados protegidos |
| **Access Token** | Token que permite aceder aos recursos |
| **Refresh Token** | Token para obter novos Access Tokens sem novo login |

---

### 2. JWT (JSON Web Tokens) - Detalhado

**O que é?**  
É um **padrão aberto (RFC 7519)** para transmitir informação de forma segura entre partes como um objeto JSON. É **assinado digitalmente**, garantindo que não foi alterado.

**Analogia completa:**  
Imagina um **passe VIP para um festival**:
- Tem o teu **nome e informações** (payload)
- Tem um **holograma de segurança** que prova que é genuíno (assinatura)
- Os seguranças podem **verificar o holograma** sem precisar de ligar à bilheteira (verificação local)

---

#### Estrutura do JWT (3 partes separadas por pontos)

Um JWT tem este aspeto:
```
xxxxx.yyyyy.zzzzz
  │      │      │
  │      │      └── Signature (Assinatura)
  │      └── Payload (Dados)
  └── Header (Cabeçalho)
```

**Exemplo real de um JWT:**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvYW8iLCJhZG1pbiI6dHJ1ZX0.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```

---

#### As 3 Partes Explicadas

**1. Header (Cabeçalho)** - Informação sobre o token
```json
{
  "alg": "HS256",    // Algoritmo usado para assinar
  "typ": "JWT"       // Tipo de token
}
```

**2. Payload (Dados)** - A informação que queres transmitir
```json
{
  "sub": "1234567890",     // Subject: ID do utilizador
  "name": "João Silva",    // Nome do utilizador
  "email": "joao@email.pt",
  "role": "admin",         // Papel/permissões
  "iat": 1516239022,       // Issued At: quando foi criado
  "exp": 1516242622        // Expiration: quando expira
}
```

**3. Signature (Assinatura)** - Garante que o token não foi alterado
```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  segredo_secreto
)
```

---

#### Claims (Reivindicações) Comuns

Os dados no Payload são chamados de "claims":

| Claim | Nome | O que significa |
|-------|------|-----------------|
| `sub` | Subject | ID único do utilizador |
| `iat` | Issued At | Timestamp de quando foi criado |
| `exp` | Expiration | Timestamp de quando expira |
| `iss` | Issuer | Quem criou o token |
| `aud` | Audience | Para quem é destinado |
| `name` | Name | Nome do utilizador (custom) |
| `role` | Role | Papel/permissões (custom) |

---

#### Como o JWT é Enviado

O JWT é enviado no **cabeçalho HTTP** de cada pedido:

```http
GET /api/produtos HTTP/1.1
Host: api.exemplo.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**"Bearer"** significa "portador" - quem porta (carrega) este token tem acesso.

---

#### Fluxo Completo de Autenticação com JWT

```
┌─────────────┐                    ┌─────────────┐
│   Cliente   │                    │   Servidor  │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       │  1. POST /login                  │
       │     {email, password}            │
       │─────────────────────────────────>│
       │                                  │
       │  2. Valida credenciais           │
       │     Gera JWT com dados do user   │
       │                                  │
       │  3. Devolve JWT                  │
       │<─────────────────────────────────│
       │                                  │
       │  4. Guarda JWT (localStorage     │
       │     ou cookie)                   │
       │                                  │
       │  5. GET /api/dados               │
       │     Authorization: Bearer JWT    │
       │─────────────────────────────────>│
       │                                  │
       │  6. Valida assinatura do JWT     │
       │     Extrai dados do utilizador   │
       │     Processa pedido              │
       │                                  │
       │  7. Devolve dados                │
       │<─────────────────────────────────│
```

---

#### JWT vs Sessões Tradicionais

| Aspeto | Sessões (Cookies) | JWT |
|--------|-------------------|-----|
| **Onde guarda estado** | No servidor (memória/BD) | No próprio token (cliente) |
| **Escalabilidade** | ❌ Difícil (sessões partilhadas) | ✅ Fácil (stateless) |
| **Tamanho** | Pequeno (só ID da sessão) | Maior (contém todos os dados) |
| **Revogação** | ✅ Fácil (apaga da BD) | ❌ Difícil (precisa de lista negra) |
| **Cross-domain** | ❌ Difícil | ✅ Fácil |

---

#### ⚠️ Importante: JWT NÃO é Encriptado!

O JWT é **assinado**, não **encriptado**!

- **Assinado** = Garante que não foi alterado (integridade)
- **Encriptado** = Esconde o conteúdo (confidencialidade)

**Qualquer pessoa pode ler o payload** decodificando o Base64. Por isso:
- ❌ **NUNCA** coloques passwords ou dados sensíveis no JWT
- ✅ Usa sempre **HTTPS** para transmitir JWTs
- ✅ Define **tempos de expiração curtos**

---

#### Exemplo em C# - Criar e Validar JWT

**Criar um JWT:**
```csharp
var claims = new[]
{
    new Claim(ClaimTypes.NameIdentifier, "123"),
    new Claim(ClaimTypes.Name, "João Silva"),
    new Claim(ClaimTypes.Role, "Admin")
};

var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("chave-secreta-muito-grande"));
var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

var token = new JwtSecurityToken(
    issuer: "minha-api",
    audience: "minha-app",
    claims: claims,
    expires: DateTime.Now.AddHours(1),
    signingCredentials: creds
);

string jwt = new JwtSecurityTokenHandler().WriteToken(token);
```

---

### 3. API Keys

**O que é?**  
Chaves simples (códigos alfanuméricos longos) que identificam a **aplicação** (não o utilizador) que está a fazer pedidos.

**Como é enviada:**
```http
GET /api/dados HTTP/1.1
Host: api.exemplo.com
X-API-Key: sk_live_abc123xyz789...
```

**Quando usar:**
- Comunicação entre servidores (server-to-server)
- APIs públicas com limites de uso
- Identificar qual aplicação está a chamar a API

**Diferença importante:**
- **API Key** → Identifica a **aplicação**
- **JWT** → Identifica o **utilizador**

---

## Minimal API

**O que é?**  
Uma abordagem **simplificada** para criar APIs em ASP.NET Core, introduzida no .NET 6. Em vez de criar classes Controller com muita estrutura, defines os endpoints **diretamente no ficheiro Program.cs** de forma concisa.

**Analogia:**  
Imagina duas formas de pedir comida:
- **Controladores tradicionais** = Ir a um restaurante formal com menu, empregados, várias etapas
- **Minimal API** = Ir a um food truck - pedes diretamente, recebes diretamente, sem cerimónias

---

### Minimal API vs Controladores Tradicionais

**Abordagem Tradicional (Controllers):**
```csharp
// ProdutosController.cs - Ficheiro separado
[ApiController]
[Route("api/[controller]")]
public class ProdutosController : ControllerBase
{
    private readonly IProdutoService _produtoService;

    public ProdutosController(IProdutoService produtoService)
    {
        _produtoService = produtoService;
    }

    [HttpGet]
    public async Task<ActionResult<List<Produto>>> GetAll()
    {
        var produtos = await _produtoService.GetAllAsync();
        return Ok(produtos);
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<Produto>> GetById(int id)
    {
        var produto = await _produtoService.GetByIdAsync(id);
        if (produto == null) return NotFound();
        return Ok(produto);
    }

    [HttpPost]
    public async Task<ActionResult<Produto>> Create(Produto produto)
    {
        var novo = await _produtoService.CreateAsync(produto);
        return CreatedAtAction(nameof(GetById), new { id = novo.Id }, novo);
    }
}
```

**Minimal API (tudo no Program.cs):**
```csharp
// Program.cs - Tudo num único ficheiro!
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IProdutoService, ProdutoService>();

var app = builder.Build();

// GET todos os produtos
app.MapGet("/api/produtos", async (IProdutoService service) =>
    Results.Ok(await service.GetAllAsync()));

// GET produto por ID
app.MapGet("/api/produtos/{id}", async (int id, IProdutoService service) =>
    await service.GetByIdAsync(id) is Produto p
        ? Results.Ok(p)
        : Results.NotFound());

// POST criar produto
app.MapPost("/api/produtos", async (Produto produto, IProdutoService service) =>
{
    var novo = await service.CreateAsync(produto);
    return Results.Created($"/api/produtos/{novo.Id}", novo);
});

app.Run();
```

---

### Comparação Lado a Lado

| Aspeto | Controladores | Minimal API |
|--------|---------------|-------------|
| **Ficheiros** | Múltiplos (um por controller) | Pode ser tudo em Program.cs |
| **Código** | Mais verboso/longo | Mais conciso/curto |
| **Estrutura** | Classes, herança, atributos | Funções lambda diretas |
| **Curva de aprendizagem** | Maior | Menor |
| **Ideal para** | APIs grandes e complexas | APIs pequenas, microserviços, protótipos |
| **Funcionalidades** | Todas disponíveis | Quase todas (algumas limitações) |

---

### Os Métodos Map (Verbos HTTP)

```csharp
// GET - Obter dados
app.MapGet("/produtos", () => listaProdutos);
app.MapGet("/produtos/{id}", (int id) => listaProdutos.Find(p => p.Id == id));

// POST - Criar dados
app.MapPost("/produtos", (Produto produto) => {
    listaProdutos.Add(produto);
    return Results.Created($"/produtos/{produto.Id}", produto);
});

// PUT - Atualizar dados (completo)
app.MapPut("/produtos/{id}", (int id, Produto produto) => {
    var existente = listaProdutos.Find(p => p.Id == id);
    if (existente == null) return Results.NotFound();
    // atualizar...
    return Results.Ok(existente);
});

// DELETE - Apagar dados
app.MapDelete("/produtos/{id}", (int id) => {
    var produto = listaProdutos.Find(p => p.Id == id);
    if (produto == null) return Results.NotFound();
    listaProdutos.Remove(produto);
    return Results.NoContent();
});
```

---

### Results - Respostas HTTP

A classe `Results` fornece métodos para devolver respostas HTTP corretas:

```csharp
Results.Ok(objeto)           // 200 - Sucesso com dados
Results.Created(url, obj)    // 201 - Criado com sucesso
Results.NoContent()          // 204 - Sucesso sem conteúdo
Results.BadRequest(erro)     // 400 - Pedido inválido
Results.NotFound()           // 404 - Não encontrado
Results.Unauthorized()       // 401 - Não autenticado
Results.Forbid()             // 403 - Sem permissão
```

---

### Injeção de Dependências em Minimal API

As dependências são injetadas **diretamente nos parâmetros** da função:

```csharp
// Registar o serviço
builder.Services.AddScoped<IProdutoService, ProdutoService>();

// O serviço é injetado automaticamente como parâmetro!
app.MapGet("/produtos", async (IProdutoService service) =>
{
    return await service.GetAllAsync();
});

// Podes injetar múltiplos serviços
app.MapPost("/encomendas", async (
    Encomenda encomenda,
    IEncomendaService encomendaService,
    IEmailService emailService,
    ILogger<Program> logger) =>
{
    logger.LogInformation("Nova encomenda recebida");
    var nova = await encomendaService.CreateAsync(encomenda);
    await emailService.EnviarConfirmacaoAsync(encomenda.Email);
    return Results.Created($"/encomendas/{nova.Id}", nova);
});
```

---

### Validação e Filtros

```csharp
// Adicionar validação
app.MapPost("/produtos", async (Produto produto, IValidator<Produto> validator) =>
{
    var resultado = await validator.ValidateAsync(produto);
    if (!resultado.IsValid)
        return Results.BadRequest(resultado.Errors);
    
    // continuar...
});

// Agrupar endpoints com tags (para Swagger/documentação)
app.MapGet("/produtos", GetProdutos).WithTags("Produtos");
app.MapPost("/produtos", CreateProduto).WithTags("Produtos");

// Adicionar autenticação a um endpoint
app.MapGet("/admin/dados", () => "Dados secretos")
   .RequireAuthorization();

// Adicionar a um grupo de endpoints
var adminGroup = app.MapGroup("/admin").RequireAuthorization();
adminGroup.MapGet("/users", GetUsers);
adminGroup.MapGet("/logs", GetLogs);
```

---

### Quando Usar Cada Abordagem?

| Usa **Minimal API** quando... | Usa **Controladores** quando... |
|-------------------------------|--------------------------------|
| API pequena (poucos endpoints) | API grande e complexa |
| Microserviços | Aplicação empresarial |
| Protótipos rápidos | Precisa de muitos filtros/middleware |
| Aprender ASP.NET Core | Equipa já conhece MVC |
| Performance é crítica | Organização por pastas é importante |

---

### Exemplo Completo - API de Tarefas (Todo)

```csharp
var builder = WebApplication.CreateBuilder(args);

// Adicionar serviços
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Swagger para documentação
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

// "Base de dados" em memória
var tarefas = new List<Tarefa>();
var nextId = 1;

// GET - Listar todas
app.MapGet("/tarefas", () => tarefas)
   .WithName("GetTarefas")
   .WithTags("Tarefas");

// GET - Obter por ID
app.MapGet("/tarefas/{id}", (int id) =>
    tarefas.Find(t => t.Id == id) is Tarefa t
        ? Results.Ok(t)
        : Results.NotFound())
   .WithName("GetTarefa")
   .WithTags("Tarefas");

// POST - Criar
app.MapPost("/tarefas", (Tarefa tarefa) =>
{
    tarefa.Id = nextId++;
    tarefa.Criada = DateTime.Now;
    tarefas.Add(tarefa);
    return Results.Created($"/tarefas/{tarefa.Id}", tarefa);
})
.WithName("CreateTarefa")
.WithTags("Tarefas");

// PUT - Marcar como concluída
app.MapPut("/tarefas/{id}/concluir", (int id) =>
{
    var tarefa = tarefas.Find(t => t.Id == id);
    if (tarefa == null) return Results.NotFound();
    tarefa.Concluida = true;
    return Results.Ok(tarefa);
})
.WithName("ConcluirTarefa")
.WithTags("Tarefas");

// DELETE - Apagar
app.MapDelete("/tarefas/{id}", (int id) =>
{
    var tarefa = tarefas.Find(t => t.Id == id);
    if (tarefa == null) return Results.NotFound();
    tarefas.Remove(tarefa);
    return Results.NoContent();
})
.WithName("DeleteTarefa")
.WithTags("Tarefas");

app.Run();

// Modelo
record Tarefa
{
    public int Id { get; set; }
    public string Titulo { get; set; } = "";
    public bool Concluida { get; set; }
    public DateTime Criada { get; set; }
}
```

**Resultado:** Com ~50 linhas de código tens uma API completa com CRUD!

---

## Injeção de Dependências (Dependency Injection)

**O que é uma dependência?**  
Quando uma classe precisa de outra classe para funcionar, dizemos que tem uma **dependência**. Por exemplo, se uma classe `EncomendaService` precisa de uma classe `EmailService` para enviar emails, então `EncomendaService` **depende** de `EmailService`.

**O que é Injeção de Dependências?**  
É uma técnica que permite **fornecer as dependências a um objeto a partir do exterior**, em vez de o objeto criar as suas próprias dependências.

**Analogia simples:**  
Imagina que vais a um restaurante. Em vez de tu ires à cozinha buscar os ingredientes e cozinhar (criar as tuas dependências), o empregado traz-te a comida pronta (as dependências são-te injetadas).

**Como funciona?**  
Usa um **contentor de Inversão de Controlo (IoC)** - um "gestor" que:
- Sabe como criar todos os objetos
- Gere o tempo de vida dos objetos
- Fornece os objetos quando são necessários

**No ASP.NET Core:**  
O contentor IoC está **integrado** e é configurado no ficheiro `Program.cs`.

```csharp
// Registar um serviço
builder.Services.AddScoped<IEmailService, EmailService>();

// Agora podes usar em qualquer controlador
public class EncomendaController {
    private readonly IEmailService _emailService;
    
    // O IoC injeta automaticamente o EmailService aqui
    public EncomendaController(IEmailService emailService) {
        _emailService = emailService;
    }
}
```

**Benefícios da Injeção de Dependências:**

| Benefício | Explicação |
|-----------|------------|
| **Melhor manutenção** | O código fica mais modular, mais fácil de alterar ou adicionar funcionalidades |
| **Testabilidade** | Podes facilmente substituir dependências reais por "falsas" para testes |
| **Escalabilidade** | Código fracamente acoplado permite expandir funcionalidades mais facilmente |

---

## Injeção de Construtor

**O que é?**  
É a forma mais comum de injeção de dependências. As dependências são passadas através do **construtor** da classe.

**Como funciona:**
1. Defines o que precisas no construtor
2. O contentor IoC vê o que precisas
3. O IoC cria os objetos necessários e passa-os ao construtor

```csharp
public class ProdutoService {
    private readonly IBaseDados _baseDados;
    private readonly ILogger _logger;
    
    // As dependências são "injetadas" através do construtor
    public ProdutoService(IBaseDados baseDados, ILogger logger) {
        _baseDados = baseDados;
        _logger = logger;
    }
}
```

---

## Singleton vs Scoped vs Transient

Estas são as três formas de configurar o **tempo de vida** de um serviço no IoC:

### 1. Singleton 🔵 (Uma vez para sempre)

**O que é:**  
O objeto é criado **apenas uma vez** quando a aplicação arranca, e essa **mesma instância** é partilhada por todos.

**Quando usar:**  
Para serviços que não mudam durante a execução (configurações, cache, loggers).

**Cuidado:**  
Como fica sempre em memória, não guardes dados que crescem muito!

```
Aplicação inicia → Cria EmailService → Toda a gente usa o MESMO EmailService → Aplicação termina
```

---

### 2. Scoped 🟢 (Uma vez por pedido)

**O que é:**  
O objeto é criado **uma vez por cada pedido HTTP** e partilhado durante esse pedido. Quando o pedido termina, o objeto é destruído.

**Quando usar:**  
Para serviços que precisam de manter estado durante um pedido (contexto de base de dados, informações do utilizador atual).

```
Pedido HTTP chega → Cria BaseDadosContext → Todos os componentes usam o MESMO → Pedido termina → Destruído
```

**Exemplo prático:**  
Quando um utilizador faz um pedido para ver os seus dados, o mesmo contexto de base de dados é usado para todas as operações desse pedido.

---

### 3. Transient 🟡 (Sempre novo)

**O que é:**  
Um **novo objeto é criado** cada vez que é pedido. Nunca há reutilização.

**Quando usar:**  
Para serviços leves e sem estado, onde precisas de uma instância limpa a cada utilização.

```
Componente A pede → Cria novo ValidadorService
Componente B pede → Cria OUTRO novo ValidadorService
Componente C pede → Cria OUTRO novo ValidadorService
```

---

### Resumo Visual:

| Tipo | Criação | Partilha | Destruição |
|------|---------|----------|------------|
| **Singleton** | 1x (no início) | Por todos | No fim da aplicação |
| **Scoped** | 1x por pedido | Durante o pedido | Fim do pedido |
| **Transient** | Sempre que pedido | Nunca | Imediatamente |

---

## SignalR

**O que é?**  
O SignalR é uma biblioteca para criar funcionalidades em **tempo real**. Permite que o servidor envie informação aos clientes **instantaneamente**, sem que o cliente precise de perguntar.

**Analogia:**  
Imagina uma conversa no WhatsApp. Não precisas de atualizar a página para ver novas mensagens - elas aparecem automaticamente. Isso é comunicação em tempo real!

**Como funciona?**  
Usa principalmente **WebSockets** - uma ligação persistente entre o browser e o servidor que permite comunicação bidirecional.

**Casos de uso:**
- 💬 Chats em tempo real
- 📊 Dashboards com dados ao vivo
- 🎮 Jogos multiplayer
- 📈 Cotações da bolsa
- 🔔 Notificações instantâneas

**Características principais:**

| Funcionalidade | Descrição |
|----------------|-----------|
| **Comunicação em tempo real** | O servidor pode enviar dados aos clientes a qualquer momento |
| **Religação automática** | Se a ligação cair, reconecta automaticamente |
| **Múltiplos transportes** | Se WebSockets não funcionar, usa alternativas (Server-Sent Events, Long Polling) |
| **Escalável** | Projetado para lidar com milhares de ligações simultâneas |

---

## Regras de Negócio

**O que são?**  
São as **condições e lógicas** que definem como os dados podem ser processados dentro de um sistema. São as "leis" da tua aplicação.

**Exemplos de regras de negócio:**
- "Um utilizador não pode fazer mais de 3 encomendas por dia"
- "O desconto máximo é de 20%"
- "Só utilizadores verificados podem publicar comentários"
- "A password deve ter pelo menos 8 caracteres"

**Porque são importantes?**
- Mantêm o **código limpo** e organizado
- Evitam **duplicação** de código
- Garantem **consistência** em toda a aplicação
- Facilitam a **escalabilidade**

**Onde implementar?**  
Na **Business Logic Layer** (camada de lógica de negócio), separada da interface e da base de dados.

---

## Docker 🐳

**O que é?**  
O Docker é uma plataforma que permite **empacotar aplicações em contentores**. Um contentor é como uma "caixa" que contém tudo o que a aplicação precisa para funcionar: código, bibliotecas, configurações, etc.

**Analogia simples:**  
Imagina que estás a mudar de casa. Em vez de transportar cada móvel e objeto separadamente, colocas tudo em contentores de mudanças. Chegando à nova casa, basta abrir os contentores e está tudo pronto. O Docker faz o mesmo com aplicações!

**Porque o Docker é melhor que máquinas virtuais?**

| Aspeto | Máquina Virtual | Docker Container |
|--------|-----------------|------------------|
| **Tamanho** | GBs (inclui SO completo) | MBs (só o necessário) |
| **Arranque** | Minutos | Segundos |
| **Recursos** | Pesado | Leve |
| **Isolamento** | Sistema completo | Partilha o kernel |

Os contentores são muito mais **leves e rápidos** porque partilham o kernel (núcleo) do sistema operativo anfitrião, em vez de terem um SO completo cada um.

---

### Arquitetura Docker

**Componentes principais:**

| Componente | O que faz | Analogia |
|------------|-----------|----------|
| **Cliente Docker** | Interface de linha de comandos para interagir com o Docker | O teu telemóvel para fazer pedidos |
| **Docker Daemon** | O "motor" que executa os contentores | A cozinha do restaurante |
| **Containerd** | Gere o ciclo de vida dos contentores | O chef que coordena tudo |
| **Runc** | Ferramenta que realmente cria e executa contentores | Os cozinheiros |
| **Docker Registry** | Armazém de imagens Docker (ex: Docker Hub) | Um supermercado de imagens |
| **Docker Networking** | Permite que contentores comuniquem entre si | Os canais de comunicação |
| **Docker Volumes** | Permite guardar dados de forma persistente | Armários de armazenamento |
| **Docker Compose** | Ferramenta para gerir aplicações com vários contentores | Uma receita com vários pratos |

---

### Imagem Docker vs Contentor

**Imagem Docker:**  
É um **modelo/template** que contém tudo o necessário para executar uma aplicação. É **imutável** (não muda). Pensa nela como uma "fotografia" da aplicação.

**Contentor Docker:**  
É uma **instância em execução** de uma imagem. É o que realmente está a correr. Podes ter vários contentores a partir da mesma imagem.

**Analogia:**  
- **Imagem** = Receita de um bolo
- **Contentor** = O bolo que fizeste a partir da receita

Podes fazer vários bolos (contentores) a partir da mesma receita (imagem)!

---

### Vantagens do Docker

| Vantagem | Explicação |
|----------|------------|
| **Portabilidade** | "Funciona no meu computador" deixa de ser problema - funciona igual em todo o lado! |
| **Consistência** | A aplicação comporta-se da mesma forma em desenvolvimento, testes e produção |
| **Escalabilidade** | Facilmente crias mais contentores para aguentar mais carga |
| **Eficiência** | Contentores são leves e partilham recursos, poupando memória e CPU |
| **Isolamento** | Problemas num contentor não afetam os outros |

---

## Pontos-Chave da Programação Web com C# 12 e .NET Core 8

### 1. IEnumerable<T> vs ICollection<T>

| Interface | Permite Iterar | Permite Modificar | Quando usar |
|-----------|----------------|-------------------|-------------|
| **IEnumerable<T>** | ✅ Sim | ❌ Não | Quando só precisas de ler/percorrer dados |
| **ICollection<T>** | ✅ Sim | ✅ Sim (Add, Remove, Clear) | Quando precisas de adicionar/remover elementos |

**Exemplo:**
```csharp
IEnumerable<string> nomes = listaNomes; // Só podes percorrer
ICollection<string> nomes = listaNomes; // Podes percorrer E adicionar/remover
```

---

### 2. ref vs out

Ambos permitem passar variáveis **por referência** (a função pode alterar o valor original), mas:

| Palavra-chave | Precisa estar inicializada? | O método tem de atribuir valor? |
|---------------|-----------------------------|---------------------------------|
| **ref** | ✅ Sim, antes de passar | ❌ Não é obrigatório |
| **out** | ❌ Não é necessário | ✅ Sim, obrigatoriamente |

**Exemplo:**
```csharp
// ref - a variável já deve ter um valor
int numero = 10;
AlterarComRef(ref numero);

// out - a variável não precisa de valor, mas o método TEM de dar um
int resultado;
CalcularComOut(out resultado);
```

---

### 3. Async e Await

**O que é?**  
`async` e `await` permitem escrever código **assíncrono** - código que pode fazer outras coisas enquanto espera por operações demoradas (como acesso a base de dados ou download de ficheiros).

**Porque é importante?**  
Melhora o desempenho porque a aplicação **não fica bloqueada** à espera de operações lentas. Enquanto espera, pode processar outros pedidos.

**Analogia:**  
Imagina que estás a cozinhar. Em vez de ficares parado a olhar para a água a ferver (síncrono), podes ir cortando legumes enquanto esperas (assíncrono).

```csharp
// Sem async - a aplicação fica bloqueada
var dados = baseDados.ObterDados(); // Espera aqui...

// Com async - a aplicação pode fazer outras coisas
var dados = await baseDados.ObterDadosAsync(); // Enquanto espera, processa outros pedidos
```

---

### 4. appsettings.json

**O que é?**  
É um ficheiro de configuração em formato JSON onde guardas **valores de configuração** da aplicação.

**Para que serve?**
- Guardar connection strings (ligações à base de dados)
- Configurações de APIs externas
- Variáveis de ambiente
- Qualquer configuração que possa mudar entre ambientes (desenvolvimento, testes, produção)

**Exemplo:**
```json
{
  "ConnectionStrings": {
    "BaseDados": "Server=localhost;Database=MinhaApp;..."
  },
  "ApiKeys": {
    "Email": "chave-secreta-aqui"
  },
  "Configuracoes": {
    "MaxTentativas": 3,
    "ModoDebug": true
  }
}
```

---

### 5. Task vs Thread

| Conceito | Nível | Descrição | Quando usar |
|----------|-------|-----------|-------------|
| **Thread** | Baixo nível | Unidade básica de execução paralela | Controlo detalhado sobre execução paralela |
| **Task** | Alto nível | Abstração para operações assíncronas | Maioria dos casos - mais simples e seguro |

**Explicação simples:**
- **Thread** é como conduzires tu próprio o carro - tens controlo total, mas és responsável por tudo
- **Task** é como usar um táxi - dizes onde queres ir e o sistema trata do resto

Na maioria dos casos, usa **Task** - é mais simples, mais seguro e o .NET gere tudo por ti!

---


