<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=C%C3%A1lculo%20de%20IMC&fontColor=ffffff&fontSize=42&fontAlignY=40&desc=Desktop%20Application%20%7C%20C%23%20%7C%20.NET%208%20%7C%20Windows%20Forms&descAlignY=62&descSize=16" width="100%" alt="Cálculo de IMC"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-Programming-813dd1?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET-8.0-813dd1?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Windows_Forms-Desktop_UI-813dd1?style=for-the-badge&logo=windows&logoColor=white"/>
</p>

<p align="center">
  <b>Aplicação desktop desenvolvida em C# com Windows Forms (.NET 8) para cálculo do Índice de Massa Corporal (IMC) e exibição da faixa de classificação correspondente.</b>
</p>

---

## 📌 Sobre o projeto

O **Cálculo de IMC (Windows Forms)** é uma aplicação desktop desenvolvida em C# utilizando a plataforma .NET 8 e Windows Forms com o objetivo de calcular o Índice de Massa Corporal (IMC) de forma rápida e intuitiva.

A partir da inserção do peso e da altura pelo usuário em uma interface gráfica amigável, o sistema realiza o cálculo matemático e apresenta o valor obtido juntamente com a classificação correspondente (como abaixo do peso, peso normal, sobrepeso, entre outras categorias).

---

## 🎯 Objetivos

- Aplicar conceitos de desenvolvimento de interfaces gráficas desktop com Windows Forms e C#.
- Implementar a lógica de cálculo do Índice de Massa Corporal ($\text{IMC} = \frac{\text{peso}}{\text{altura}^2}$).
- Classificar automaticamente o resultado de acordo com as faixas padrão de avaliação corporal.
- Construir uma interface limpa, responsiva a eventos de clique e de fácil utilização.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **C#** | Linguagem principal para implementação dos eventos, cálculos e regras de classificação |
| **.NET 8 (`net8.0-windows`)** | Plataforma de desenvolvimento e execução da aplicação |
| **Windows Forms** | Construção da interface gráfica desktop (*Forms*, *TextBoxes*, *Labels* e *Buttons*) |

---

## 🏗️ Arquitetura e estrutura

A aplicação segue a estrutura padrão de projetos Windows Forms em .NET, separando a definição visual dos componentes da lógica de programação:

- **Ponto de Entrada (`Program.cs`):** Responsável por inicializar a aplicação Windows Forms e carregar o formulário principal.
- **Interface Gráfica (`Form1.Designer.cs` e `Form1.resx`):** Contém a declaração, posicionamento e propriedades visuais dos controles da tela (campos de entrada de peso/altura, botões e rótulos de resultado).
- **Lógica e Eventos (`Form1.cs`):** Implementa os manipuladores de eventos (*Event Handlers*), a captura dos valores digitados, o cálculo do IMC e a definição da categoria resultante.

<pre>
Calculo-de-IMC-windows-forms/
├── Calculo_imc.sln         # Arquivo de solução do Visual Studio
├── Calculo_imc.csproj      # Configurações e target framework do projeto (.NET 8.0 Windows)
├── Program.cs              # Ponto de entrada da aplicação
├── Form1.cs                # Código-fonte com a lógica de cálculo e eventos do formulário
├── Form1.Designer.cs       # Definição visual gerada dos componentes do formulário
├── Form1.resx              # Recursos e metadados visuais do formulário
└── README.md               # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para executar e compilar o projeto localmente, é necessário ter:

- Sistema operacional **Windows** (necessário para execução nativa do Windows Forms).
- **.NET 8.0 SDK** (com suporte a `net8.0-windows`) instalado.
- IDE de desenvolvimento **Visual Studio 2022** (com a carga de trabalho *Desenvolvimento para desktop com .NET* instalada).
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/Calculo-de-IMC-windows-forms.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd Calculo-de-IMC-windows-forms
</pre>

### 3. Execute a aplicação

Abra o arquivo de solução `Calculo_imc.sln` no **Visual Studio** e pressione **F5** (ou clique em **Iniciar**) para compilar e abrir a interface gráfica.

*(Alternativamente, execute via terminal na raiz do projeto com o comando `dotnet run`).*

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos essenciais de desenvolvimento desktop com C# e .NET:

- Programação orientada a eventos (*Event-Driven Programming*) no Windows Forms.
- Manipulação de controles visuais (`TextBox`, `Button`, `Label`) e propriedades de interface.
- Conversão de tipos de dados (`string` para `double` / `float`) e formatação numérica.
- Estruturas condicionais encadeadas (`if` / `else if`) para classificação das faixas de IMC.
- Estruturação de soluções e projetos no ecossistema Visual Studio / .NET 8.

---

## 🔮 Possíveis evoluções

- Validação de entradas e tratamento de exceções (`TryParse`) para evitar falhas com campos vazios ou caracteres inválidos.
- Alteração dinâmica de cores ou indicadores visuais na tela conforme o nível de risco da classificação obtida.
- Adição de botão para limpar os campos e iniciar um novo cálculo rapidamente.
- Implementação de histórico local de medições para acompanhamento da evolução do usuário.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido para praticar desenvolvimento de interfaces desktop com C#, .NET e Windows Forms.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>
