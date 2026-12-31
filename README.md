# SwaggerDemo

A clean, practical ASP.NET Core Web API demo project showcasing how to integrate and configure **Swagger / OpenAPI** documentation in modern .NET.

---

## 📁 Project Structure

```text
SwaggerDemo/
├── src/
│   └── SwaggerDemo.Api/    # Main ASP.NET Core Web API project
├── SwaggerDemo.slnx        # .NET Solution file
├── .gitignore
└── README.md
```

---

## 🛠️ Tech Stack

* **.NET** (ASP.NET Core Web API)
* **OpenAPI / Swagger UI** (`Swashbuckle.AspNetCore` / `Microsoft.AspNetCore.OpenApi`)

---

## 🚀 Getting Started

### Prerequisites

* [.NET SDK](https://microsoft.com) installed on your machine
* Visual Studio 2022+, JetBrains Rider, or VS Code with C# Dev Kit

### Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd SwaggerDemo
   ```

2. **Restore dependencies:**
   ```bash
   dotnet restore
   ```

3. **Run the API:**
   ```bash
   dotnet run --project src/SwaggerDemo.Api
   ```

4. **Open Swagger UI:**
   Once the app starts, open your browser and navigate to:
   ```text
   https://localhost:<port>/swagger
   ```
   *(Check your terminal output or `Properties/launchSettings.json` for the exact HTTP/HTTPS port.)*

---

## 🌿 Branching & Contribution Workflow

* **`develop`** — Default active development branch.
* **Feature branches** — Use the `feature/<short-description>` naming convention when adding new examples (e.g., `feature/jwt-auth`, `feature/xml-comments`).

---

## 📄 License

This project is open source and available for learning and reference purposes.
