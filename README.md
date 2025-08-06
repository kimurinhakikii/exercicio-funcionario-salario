# Projeto: Gestão de Salário de Funcionário

## 📝 Descrição

Este é um programa de console em C# que gerencia as informações salariais de um funcionário. A aplicação calcula o salário líquido com base no salário bruto e em um valor de imposto e, adicionalmente, permite aplicar um aumento percentual sobre o salário bruto.

## ✨ Funcionalidades

* Registra o nome, o salário bruto e o valor do imposto de um funcionário.
* Calcula o salário líquido subtraindo o imposto do salário bruto.
* Exibe os dados do funcionário, incluindo o nome e o salário líquido formatado.
* Permite aplicar um aumento salarial com base em uma porcentagem informada pelo usuário.
* Exibe os dados atualizados do funcionário após o reajuste salarial.

## 🚀 Tecnologias Utilizadas

* **C#**: Linguagem de programação.
* **.NET 8.0**: Framework de desenvolvimento.

## 📂 Estrutura do Projeto

A estrutura de arquivos do projeto é a seguinte:

```
/Course
|-- Funcionario.cs            # Define a classe Funcionario e suas regras de negócio.
|-- Program.cs                # Contém o fluxo de execução principal e a interface com o usuário.
|-- ExercicioFuncionario.csproj # Arquivo de configuração do projeto.
|-- Course.sln                # Arquivo de solução do Visual Studio.
```

* `Funcionario.cs`: Contém a classe `Funcionario` com os seguintes membros:
    * **Atributos**: `Nome`, `SalarioBruto`, `Imposto`.
    * **Métodos**:
        * `SalarioLiquido()`: Retorna o valor do salário bruto após a dedução do imposto.
        * `AumentarSalario(double porcentagem)`: Atualiza o salário bruto com base em um percentual de aumento.
        * `ToString()`: Sobrescreve o método para retornar uma representação em string dos dados do funcionário (nome e salário líquido).
* `Program.cs`: Orquestra a interação com o usuário, coletando dados, processando as operações e exibindo os resultados no console.

## 🏃 Como Executar o Projeto

1. Faça o download ou clone este repositório.
2. Abra seu terminal na pasta raiz do projeto.
3. Execute o comando a seguir para iniciar a aplicação:
   ```bash
   dotnet run --project Course/ExercicioFuncionario.csproj
   ```
4. Insira as informações solicitadas pelo programa no console.
