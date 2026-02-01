# Projeto: Gestão de Salão de Festas (Windows Forms + SQL Server)

Descrição
- Aplicação Windows Forms em C# para gerir clientes, salões (halls) e reservas.
- Banco de dados: SQL Server (script incluído).
- Acesso a dados via ADO.NET.

Requisitos
- Visual Studio (recomendo 2019/2022).
- .NET Framework (crie um projecto Windows Forms .NET Framework 4.7.2 ou 4.8).
- SQL Server ou SQL Server Express / LocalDB.

Passos para executar
1. Crie a base de dados:
   - Abra o SQL Server Management Studio (ou o seu client).
   - Execute o script `Database.sql` (fornecido abaixo) para criar a base `SalonDB` e as tabelas.

2. Crie o projecto no Visual Studio:
   - File -> New -> Project -> Windows Forms App (.NET Framework) (nome: `SalonManagement`).
   - Substitua o `Program.cs` padrão pelos arquivos fornecidos.
   - Adicione os arquivos `.cs` (MainForm.cs, Database.cs, Models.cs).
   - Adicione um arquivo `App.config` com a connection string (veja abaixo).

3. Ajuste a connection string:
   - No `App.config`, ajuste o `Data Source` para o seu servidor (ex.: `(localdb)\MSSQLLocalDB` ou `.`).
   - Confirme que `Initial Catalog=SalonDB` (nome do DB criado pelo script).

4. Build e Run:
   - Compile e execute. A aplicação abre a janela principal onde pode gerir clientes, salões e reservas.

Observações
- Implementação simples para gestão básica (CRUD).
- Não inclui autenticação/segurança avançada — para produção, implemente parâmetros, validação e tratamento de erros adicionais.