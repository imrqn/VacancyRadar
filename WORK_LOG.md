# VacancyRadar — журнал выполненной работы (Web-часть)

> Файл для итогового отчёта. Каждая запись — что и где сделано, с ссылками на issue.

## Issue #17 — [Web] Connect AppDbContext to Web project (done)

**Файлы:**
- `src/VacancyRadar.Web/Program.cs` — добавлена регистрация `builder.Services.AddDbContext<AppDbContext>` через Npgsql (строка подключения `ConnectionStrings:DefaultConnection`, MigrationsAssembly = `VacancyRadar.Infrastructure`), а также `AddScoped<IAnalyticsService, AnalyticsService>()`.
- `src/VacancyRadar.Web/appsettings.json` — секция `ConnectionStrings:DefaultConnection` для локального PostgreSQL (docker-compose). В git реальный пароль не коммитится; создан шаблон `src/VacancyRadar.Web/connectionstring.example.txt`.
- `src/VacancyRadar.Infrastructure/AppDbContext.cs` — заполнен контекст: `DbSet<Vacancy/Company/Skill>`, конфигурация в `OnModelCreating`: уникальные индексы (`Source+ExternalId`, `Company.Name`, `Skill.Name`), длины строк, точность decimal для зарплат, FK `Vacancy→Company` с `DeleteBehavior.SetNull`.
- `src/VacancyRadar.Application/Services/Analytics/` — созданы `IAnalyticsService`, `AnalyticsService`, `AnalyticsDtos` (сервисы аналитики, необходимые для Dashboard #15 и совместимые с #14).

## Issue #15 — [Web] Dashboard with Chart.js (main page) (done)

**Файлы:**
- `src/VacancyRadar.Web/Controllers/HomeController.cs` — контроллер внедрен через DI `IAnalyticsService`; `Index` загружает `DashboardData` (30 дней, top-10) и отдаёт его в представление. Добавлен fallback: если БД недоступна (PostgreSQL ещё не поднят командой по базе), страница рендерится с пустыми графиками вместо ошибки 500.
- `src/VacancyRadar.Application/Services/Analytics/AnalyticsDtos.cs` — расширен `DashboardData`: добавлено поле `AvgSalaryBySkill` (record `SkillAvgSalary(Name, AvgSalary, Count)`).
- `src/VacancyRadar.Application/Services/Analytics/AnalyticsService.cs` — добавлен запрос средней зарплаты по скиллам (мидпоинт диапазона salary_min/max, считается в памяти после EF-запроса из-за ограничений трансляции).
- `src/VacancyRadar.Web/Views/Home/Index.cshtml` — главная страница-dashbord на Bootstrap 5:
  - 4 stat-карточки: Total vacancies / New today / Companies / Avg salary;
  - alert-подсказка при отсутствии данных;
  - **4 графика Chart.js 4.x (CDN chart.umd.min.js)** согласно issue:
    1. Top-10 skills — горизонтальный bar;
    2. Average salary by skill — горизонтальный bar;
    3. Distribution by source — pie;
    4. Dynamics by day — line (fill, tension 0.3);
  - данные сериализуются в JSON прямо в представлении (`System.Text.Json`, camelCase) и подставляются в `<script>` через `@Html.Raw`; скрипты подключены через `@section Scripts` (в `_Layout.cshtml` есть `RenderSectionAsync("Scripts")`).

**Проверка:** решение собирается (`dotnet build`), страница `/` отдаёт dashboard; при пустой/недоступной БД графики рендерятся пустыми без падения приложения.

## Заметки для следующих задач
- #16 (Vacancies list page с фильтрами) будет использовать тот же `AppDbContext` + новый `VacancyFilterViewModel`.
- #18 (Styling/CSS) — сейчас используются стандартные bootstrap-стили шаблона + inline классы; вынести палитру графиков и карточки в `wwwroot/css/site.css`.
- Для #12 (миграции) `MigrationsAssembly` уже указан как `VacancyRadar.Infrastructure` — миграции создавать там.
