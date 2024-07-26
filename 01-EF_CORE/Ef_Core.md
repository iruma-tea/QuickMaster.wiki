# 1. EF Core

## 1.2. Mariadb(MySQL)を利用する場合

### 1.2.1. ライブラリパッケージのインストール

|パッケージ|インストールコマンド|
|:---|:---|
|dotnet-ef|dotnet tool install --global dotnet-ef --version 8.0.7|
|dotnet-aspnet-codegenerator|dotnet tool install --global dotnet-aspnet-codegenerator --version 8.0.3|
|Pomelo.EntityFrameworkCore.MySql|dotnet add package Pomelo.EntityFrameworkCore.MySql --version 8.0.2|
|Microsoft.EntityFrameworkCore.Design|dotnet add package Microsoft.EntityFrameworkCore.Design --version 8.0.7|
|Microsoft.EntityFrameworkCore.Tools|dotnet add package Microsoft.EntityFrameworkCore.Tools --version 8.0.7|
|Microsoft.VisualStudio.Web.CodeGeneration.Design|dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design --version 8.0.3|
|Microsoft.EntityFrameworkCore.SqlServer|dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 8.0.7|

### 1.2.2. Mariadbの準備
1. データベースの作成
   1. `CREATE DATABASE quick_master_dotnet CHARACTER SET utf8mb4;`
2. データベースユーザーの作成
   1. `GRANT ALL PRIVILEGES ON quick_master_dotnet.* TO dotnetusr@"%" IDENTIFIED BY 'dotnetpass';`

## 1.3. モデルクラスの定義を作成する

## 1.4. Contextクラスの作成する

## 1.5. データベース接続文字列を定義する
1. appsettings.jsonにデータベース接続文字列を追記する  
```
  "ConnectionStrings": {
    "MyContext": "server=127.0.0.1;database=quick_master_dotnet;user=dotnetusr;password=dotnetpass;"
  },
```
## 1.6. アプリにコンテキストクラスを登録する
1. Program.csに以下を追記する
```
builder.Services.AddDbContext<MyContext>(options =>
{
    var connectionString = builder.Configuration.GetConnectionString("MyContext");
    options.UseMySql(connectionString, ServerVersion.AutoDetect(connectionString));
});
```

## 1.7. マイグレーションを実行する
1. マイグレーションを追加
   1. `dotnet ef migrations add Initial`
2. データベースに反映
   1. `dotnet ef database update`
