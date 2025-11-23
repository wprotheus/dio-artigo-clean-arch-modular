# DIO - DIO Campus Expert | Turma 14

## Autor
🔸[wprotheus](https://github.com/wprotheus)

---

### Artigo: ```Clean Architecture Modular em Aplicativos Mobile```

Atividade desenvolvida para o desafio 3 do ***DIO Campus Expert | Turma 14***. Sugestões e orientações podem ser encontradas no [link do desafio](https://web.dio.me/lives/desafio-03-dio-campus-expert-turma-14).  
<small><sup>Obs.: O link acima somente é acessado através de uma conta na plataforma DIO.</sup></small>

>---

# 📱 Clean Architecture Modular em Aplicativos Mobile
##### Uma abordagem direta, atual e orientada a limites reais  

--- 

#### 🚀 Resumo Executivo

Clean Architecture, quando aplicada de forma superficial, não resolve os problemas reais de crescimento, manutenção e escalabilidade de um aplicativo mobile.
Este artigo apresenta uma visão concisa e pragmática: *Clean Architecture só funciona de verdade quando combinada à modularização orientada ao domínio*. A seguir, você encontrará conceitos diretos, exemplos e explicações que mostram como transformar essa abordagem numa arquitetura sólida.

---

## 📚 Conteúdo

### 🧩 1. Por que Clean Architecture sozinha não funciona?

Clean Architecture, aplicada apenas como camadas (**UI** → **Use Cases** → **Repositórios**), gera uma sensação de organização, *mas não impede o acoplamento estrutural*. O problema maior é que o projeto cresce sem limites claros.

#### 💥 Problemas típicos:

- Estrutura bonita, comportamento monolítico.
- Alterar uma feature gera efeitos colaterais em outras.
- Build lenta e frágil.
- Testes custosos e pouco confiáveis.
- Equipe presa no mesmo módulo, sem paralelismo.

>*NOTA:* sem ***modularização real***, *Clean Architecture* é apenas estética.

---

### 🧱 2. Modularização orientada ao domínio

A modularização não é divisão de pastas — é divisão de *limites reais de código*.
Cada módulo é uma unidade isolada, com responsabilidades claras e evolução independente.

##### 🗂️ Tipos de módulos recomendados:  

🔹 Feature Modules  
###### ➡️ Cada grande funcionalidade isolada, por exemplo:  
- ```feature-auth```
- ```feature-payments```
- ```feature-profile```
- ```feature-notifications```

🔹 Core Modules  
###### ➡️ Componentes estáveis e compartilháveis:
- ```core-domain```
- ```core-network```
- ```core-database```
- ```core-ui```

##### 🎯 Benefícios diretos:  
- Build mais rápida.
- Testes independentes.
- Menos regressões.
- Equipes trabalhando paralelamente.
- Substituição de tecnologias sem impacto global.
>*Regra prática:* O ***módulo*** é a menor unidade de evolução do sistema.

---

### ⚙️ 3. Clean Architecture aplicada na prática

A aplicação real da Clean Architecture deve ser pragmática, não dogmática.

---

#### 3.1. Domínio independente de plataforma

O domínio deve viver num módulo puro:

- ```Entities```
- ```Value Objects```
- ```Use Cases```
- ```Interfaces```
- ```Regras de Negócio```

***Sem*** dependência de Android, iOS ou frameworks.

##### 🔎 Por quê?

- Testes rápidos
- Regras de negócio duráveis
- Proteção contra mudanças de UI ou backend

---

#### 3.2. Data plugável

A camada de dados implementa contratos definidos no domínio.

Inclui:
- DTOs
- Data Sources
- Repositórios específicos
- Estratégias de cache
- Mapeamentos ```Entity ↔ DTO```

##### 📌 Vantagens:  
- Backend substituível
- Offline-first facilitado
- Múltiplas fontes coexistindo (```API + BD + fila```)
 
---

#### 3.3. UI declarativa e reativa

Com ```Compose/SwiftUI```, a UI passa a reagir ao estado.

Fluxo comum:

```
State → UI → Event → Use Case → New State
```

##### 🧠 Recomendações:

- Estados imutáveis
- Eventos explícitos
- UI apenas refletindo o estado
- Regras fora da UI

---

### 🔗 4. Comunicação entre módulos sem acoplamento

A comunicação entre módulos deve acontecer exclusivamente por contratos.

---

#### 4.1. Contratos ao invés de implementações

Cada módulo expõe apenas:  

- Interfaces
- Tipos essenciais
- Use Cases
- Navegadores (navigation contracts)

***Nada mais❗***

---

#### 4.2. Dependency Injection como cola estrutural

```DI``` conecta módulos sem que um conheça o outro.

Exemplo:

```kotlin
interface AuthNavigator {
    fun goToHome()
}
```

A implementação pode estar no módulo ```app``` ou ```navigation```.

---

#### 4.3. Navegação desacoplada

O módulo de autenticação não sabe quem é o ```“home”```.
Ele apenas chama o contrato.

Vantagens:
- Ciclos de dependência impossíveis
- Substituição de telas ou fluxos sem impacto
- Testes isolados

---

#### 4.4. Benefícios estruturais finais

- Arquitetura resistente a mudanças
- Features independentes
- Menos regressões
- Evolução contínua com previsibilidade

---

### 🏁  Conclusão

Clean Architecture deixa de ser um desenho em slides quando aplicada com modularização orientada a domínios. A combinação desses dois pilares cria um ecossistema saudável, escalável e preparado para evoluções tecnológicas inevitáveis — novas UIs, novos backends, novas regras.

>***Arquitetura boa não é a mais bonita. É a que continua funcionando quando o projeto triplica.***

>---

## 📖 Referências e Leituras Complementares  

### <img src="android.png" alt="logo Android" width="26px"/> Android

- [**Guide to Android App Modularization — Google**](https://developer.android.com/topic/modularization)

- [**Modular Clean Architecture for Android with Feature-Based Layers**](https://medium.com/@chetan.ansel/modular-clean-architecture-for-android-with-feature-based-layers-e87e96f8caf6)

- [**Clean Architecture in Kotlin & Android**](https://carrion.dev/en/posts/clean-architecture/)

- [**Android Architecture Guidelines — Google**](https://developer.android.com/topic/architecture)

- [**State and UDF in Jetpack Compose**](https://developer.android.com/jetpack/compose/state)

---

### <img src="ios.png" alt="logo Apple iOS" width="26px"/> iOS

- [**Clean Architecture in iOS Development: A Comprehensive Guide**](https://medium.com/@dyaremyshyn/clean-architecture-in-ios-development-a-comprehensive-guide-7e3d5f851e79)

- [**Modern Modularization for SwiftUI + Swift Package Manager**](https://nimblehq.co/blog/modern-approach-modularize-ios-swiftui-spm)

- [**Structuring a Scalable iOS App with Modular Architecture**](https://swift-pal.com/how-to-structure-a-scalable-ios-app-with-modular-architecture-b0130da83bca)

---

### Fundamentos Arquiteturais

- [**The Clean Architecture — Robert C. Martin (Uncle Bob)**](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html)

- [**SOLID Principles — Base Conceitual**](https://en.wikipedia.org/wiki/SOLID)

- [**Introdução ao padrão MVI**](https://hannesdorfmann.com/android/mosby3-mvi-1/)

---

##### Obs.: **Material elaborado a partir de conhecimento técnico, boas práticas e padrões arquiteturais utilizados no ecossistema mobile, assim como o uso de AI para ajustes e polimentos das ideias.**

